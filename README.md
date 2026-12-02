# SavvyAviation File Upload API

SavvyAviation provides an API for 3rd party developers to build applications that can upload files directly into a user's account.

## Authentication

It is not desirable for a user to provide their SavvyAviation credentials (i.e. email and password) to a third party service because that would:

- Give the application full access to their account
- Make it impossible to easily revoke access from that application

Instead, the user creates an API token and gives it to the application. Every request in this document carries a token.

### What a token allows

A token acts as the user who created it. Savvy does not know or track which application holds it. Each token carries two limits that the user chooses when creating it:

**Permissions.** Either "everything", or a list of these:

| Permission | Allows |
|---|---|
| `engine_data_upload` | [Uploading engine data](#file-upload-api) and checking its upload status. |
| `borescope_upload` | Listing borescope image sets, creating them and uploading images to them ([steps 2 to 4](#2-get-borescope-image-sets-for-aircraft) of the borescope API; step 5 goes straight to S3 and takes no token). |
| `borescope_analysis` | [Requesting borescope analysis](#6-request-analysis) on an image set. |

[Get Aircraft](#get-aircraft-endpoint) works with every token, whatever its permissions.

**Aircraft.** Either "all aircraft I have access to", or a list of specific aircraft. "All aircraft" includes aircraft the user gains access to later. A specific list is fixed: aircraft added to the account later are not on it.

"Everything" also includes permissions Savvy adds later. A token with a list of permissions gets only those.

Savvy checks both limits, and the user's own access, on every request. If the user loses access to an aircraft (for example, a co-owner is removed), the token stops working for that aircraft, even if it is on the token's list. A token never allows more than the user can do in Savvy: for example, engine data can be uploaded only to aircraft the user owns.

A request the token does not allow is refused with 403. Each endpoint reports errors in its own format: see [Get Aircraft](#get-aircraft-endpoint), [Upload errors](#upload-errors) and the borescope [Errors](#errors).

### Creating a token in Savvy

1. Log into [SavvyAviation](https://apps.savvyaviation.com/)
2. Open "Account", then "API Access" (under "Connections")
3. Under "Create a token", type a name for the token, for example the name of the app it is for. Borescope image sets created with the token show this name.
4. Choose what the token may do and which aircraft it covers
5. Click "Create Token"
6. Copy the token and enter it into the application

The same page lists the user's tokens with their permissions, aircraft, creation date and the date each was last used. "Delete" revokes a token. "Regenerate" gives a token a new value and stops the old value working, so an app using the old value must be given the new one.

### Requesting a token from your app

Rather than asking the user to copy a token, an app can send the user to a token request link. The user signs in to Savvy if needed, reviews the request, and Savvy sends the new token back to the app.

```text
https://apps.savvyaviation.com/account/request-api-token/?app_name=MyAwesomeApp&callback_url=myawesomeapp://savvy-token&scope=borescope_upload,borescope_analysis&registration_no=N12345&state=8f3a2c
```

| Parameter | Required | Description |
|---|---|---|
| `app_name` | yes | Your app's name, at most 80 characters. The page shows it to the user and it becomes the token's name, which Savvy shows on [borescope image sets](#3-create-borescope-image-set) the token creates. |
| `callback_url` | yes | Where Savvy sends the result. Any absolute URL, typically `https://` or your app's own scheme (for example `myawesomeapp://`). `javascript:`, `data:`, `vbscript:`, `file:` and `blob:` URLs, and anything that is not an absolute URL, are refused. |
| `scope` | no | The permissions you are asking for, comma-separated, from the [permissions table](#what-a-token-allows). Leave it out to ask for everything. |
| `registration_no` | no | The tail number of the aircraft you want the token for. Matching ignores case, spaces, dashes and a missing leading `N`. |
| `state` | no | Any value. It is returned unchanged with the result, so you can match the result to your request and reject results you did not ask for. |

If `app_name` or `callback_url` is missing or refused, or `scope` names a permission Savvy does not know, the page says "This link cannot be used", names the problem, and offers no way to create a token.

**What the user sees.** The page says that an app calling itself `app_name` is asking for access, and shows the full callback URL the token will be sent to. Then:

- **Permissions.** With `scope`, the requested permissions are listed and ticked. The user can untick any of them but cannot add others. Without `scope`, the user chooses "Everything" (the default) or picks specific permissions.
- **Aircraft.** With `registration_no`, the page starts on "Only these" with that aircraft ticked, and the user can tick others or switch to all aircraft. If the aircraft is not in the user's account, the list starts with nothing ticked and says so. Without `registration_no`, the page starts on "All aircraft I have access to".

The user then clicks **Create token** or **Decline**. After creating the token, the user clicks "Go to `app_name`" to return to your app.

**On confirm**, the user is sent to `callback_url` with these parameters added to its query string. Parameters and a fragment already in `callback_url` are kept.

| Parameter | Value |
|---|---|
| `token` | The new token. |
| `state` | Your `state`, unchanged. Left out if your link had none. |
| `scope` | The permissions granted, comma-separated, or `all`. |
| `aircraft` | The ids of the aircraft granted, comma-separated, as [Get Aircraft](#get-aircraft-endpoint) returns them, or `all`. |

```text
myawesomeapp://savvy-token?token=[YOUR_TOKEN]&state=8f3a2c&scope=borescope_upload&aircraft=15678
```

The user can grant less than you asked for. Use `scope` and `aircraft` from the result, not what your link asked for. Values are URL-encoded, so a comma arrives as `%2C` until you decode the query string.

**On decline**, the user is sent to `callback_url` with `error=access_denied` and your `state`. No token is created.

```text
myawesomeapp://savvy-token?error=access_denied&state=8f3a2c
```

Every confirmed request creates a new token. Savvy never sends back a token that already exists, so each install of your app gets its own token, and the user can revoke one without affecting the others.

## Redirection Support

Applications implementing the APIs in this document MUST support 301 and 302 HTTP redirection, in order to support any future URL changes.

## Get Aircraft Endpoint

The "Get Aircraft" end-point supports a POST operation with URLEncoded parameters:

| Parameter | Required | Description |
|---|---|---|
| `token` | yes | The user's API token. |
| `include_shared` | no | Set to `true` to also list aircraft that are shared with the user and that the user can upload borescope images to. Without it, only aircraft the user owns are listed. |

```bash
curl -X POST https://apps.savvyaviation.com/get-aircraft/ --form "token=[YOUR_TOKEN]"

# Also list aircraft shared with the user (for borescope uploads)
curl -X POST https://apps.savvyaviation.com/get-aircraft/ --form "token=[YOUR_TOKEN]" --form "include_shared=true"
```

It returns a "application/json" response, as an array of objects. The array may be empty. Aircraft the user owns come first, followed by shared aircraft ordered by registration.

A token limited to specific aircraft lists only those aircraft that the user can still reach, and lists the shared ones among them whether or not `include_shared` is set, because the user chose them. A token for all aircraft lists what is described above.

Each object contains the following fields:

| Field | Type | Description |
|---|---|---|
| `id` | integer | Database id of the aircraft. |
| `registration_no` | string | Aircraft registration (tail number). |
| `accessType` | string | How the user has access to this aircraft: `owner`, `co_owner`, `service_center` or `shared` today. More values may be added later: treat a value you do not recognise as a shared aircraft. See [Shared aircraft](#shared-aircraft). |
| `eligibleForBorescopeAnalysis` | boolean | Whether the aircraft and the user allow borescope image analysis to be requested. This requires a subscription plan on the aircraft that includes borescope analysis (Analysis, QA, MX, or Prebuy). It is also `false` when the user's account type cannot request borescope analysis. Today that includes service-center technicians. It says nothing about the token: calling [Request Analysis](#6-request-analysis) also needs the `borescope_analysis` permission. Show the "Request Analysis" action only when this flag is `true` and your token has that permission. The value is recomputed on every call, so it reflects eligibility at request time. |
| `serviceUpgradeUrl` | string (URI) | Deep link to the SavvyAviation web app plan page for this specific aircraft, where the owner can upgrade to a subscription that includes borescope analysis. Present only when `eligibleForBorescopeAnalysis` is `false` **and** `accessType` is `owner`, because only the owner can change the aircraft's plan. It is returned whatever the token's limits. Otherwise the field is omitted entirely (not returned as `null`). |

Example response when the aircraft is eligible for borescope analysis:

```json
[{ "registration_no": "N123", "id": 15678, "accessType": "owner", "eligibleForBorescopeAnalysis": true }]
```

Example response when the aircraft is not eligible:

```json
[{
  "registration_no": "N123",
  "id": 15678,
  "accessType": "owner",
  "eligibleForBorescopeAnalysis": false,
  "serviceUpgradeUrl": "https://apps.savvyaviation.com/account/plan/15678"
}]
```

Example response with `include_shared=true`:

```json
[
  { "registration_no": "N123", "id": 15678, "accessType": "owner", "eligibleForBorescopeAnalysis": true },
  { "registration_no": "N456", "id": 20411, "accessType": "co_owner", "eligibleForBorescopeAnalysis": false },
  { "registration_no": "N789", "id": 31002, "accessType": "service_center", "eligibleForBorescopeAnalysis": false }
]
```

A missing or unknown token gets 404 with the plain-text body `Not found`. This endpoint does not use the [JSON error format](#errors).

### Shared aircraft

With `include_shared=true`, the response also lists aircraft the user does not own but can upload borescope images to. `accessType` says how the user has access:

| `accessType` | Meaning |
|---|---|
| `owner` | The user is the aircraft's owner (primary contact). |
| `co_owner` | The owner added the user as a co-owner and left the "Upload borescope images" permission on. |
| `service_center` | The user is a technician at a service center that the owner shared the aircraft with, or the service center created the aircraft itself. |
| `shared` | The owner shared the aircraft with the user (an older form of sharing) and granted the "Upload borescope images" permission. |

New values may be added to this list. Your app must accept a value it does not recognise, and should treat it like `shared`.

An aircraft is listed once. If the user has access in more than one way, a co-owner or `shared` grant takes precedence over a service-center grant.

Shared aircraft are listed only when the user can upload borescope images to them. A co-owner whose "Upload borescope images" permission is off, or whose invitation is still pending, does not see the aircraft. The [Borescope Image Management API](#borescope-image-management-api) endpoints accept every aircraft in this list.

Shared aircraft are for borescope uploads only. The [File Upload API](#file-upload-api) for engine data still accepts only aircraft the user owns, and returns 403 for a shared aircraft. That is why `include_shared` is opt-in.

## File Upload API

SavvyAviation provides two mechanisms for uploading files:

1. **V1 Upload API (Legacy)** - The original direct file upload method. No longer supported.
2. **V2 Upload API (Recommended)** - The new S3 presigned URL upload method with improved status tracking

Both V2 endpoints need a token with the `engine_data_upload` permission that covers the aircraft.

### V2 Upload API (Recommended)

The V2 Upload API provides a more robust upload mechanism using S3 presigned URLs and improved status tracking. The process involves three steps:

1. Request an upload URL
2. Upload the file directly to S3
3. Check the upload status

#### Step 1: Request an Upload URL

To request an upload URL, make a POST request to the following endpoint. Only aircraft the user owns are accepted.

Engine monitor files from twins need nothing extra. When one monitor records both engines, Savvy works out which readings belong to which engine from the file itself. When each engine has its own monitor, upload each file the same way.

```bash
curl -X POST https://apps.savvyaviation.com/request_upload_url/AIRCRAFT_ID/ --form "token=YOUR_API_TOKEN" --form "filename=U130214.JPI"
```

The response will include a presigned S3 URL and the necessary fields to complete the upload:

```json
{
  "status": "OK",
  "id": "[FILE_ID]",
  "upload_url": "[UPLOAD_URL]",
  "fields": {
    "key": "[KEY]",
    "AWSAccessKeyId": "[AWS_ACCESS_KEY_ID]",
    "x-amz-security-token": "[SECURITY TOKEN]",
    "policy": "[POLICY]",
    "signature": "[SIGNATURE]"
  }
}
```

#### Step 2: Upload the File to S3

Use the presigned URL and fields from the previous step to upload the file directly to S3:

```bash
curl -X POST "[URL]" \
  -F "key=[KEY]" \
  -F "AWSAccessKeyId=[AWS_ACCESS_KEY_ID]" \
  -F "policy=[POLICY]" \
  -F "signature=[SIGNATURE]" \
  -F "x-amz-security-token=[SECURITY TOKEN]" \
  -F "file=@/Users/flyer/development/engine_data_samples/JPI/U130214.JPI"
```

A successful upload will return HTTP 204.

#### Step 3: Check Upload Status

After uploading the file, you can check the status of the processing using the file ID returned in step 1:

```bash
curl -X GET "https://apps.savvyaviation.com/upload_status/[FILE_ID]/" \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

The token can also be passed as a `token` query parameter, but the header is preferred.

The 200 response will include the current status of the file processing:

```json
{
  "id": "[FILE_ID]",
  "status": "parsing"
}
```

Possible upload_status values include:

- "init" - Initial state, workflow has not started yet
- "waiting_for_file_upload" - Waiting for the file to be uploaded to S3
- "file_not_found" (final state) - File not found in S3. This happens if about 11 minutes pass and the file is not uploaded.
- "compute_hash_digest" - Computing file hash digest
- "unable_to_compute_hash" (final state) - Unable to compute file hash digest
- "duplication" (final state) - File is an exact duplicate of another file for this aircraft. See logs for details using status call.
- "parsing" - Parsing the file
- "failure" (final state) - File processing failed. See logs for details using status call
- "timeout" (final state) - Processing timed out. See logs for details using status call
- "success" (final state) - File processed successfully
- "flight duplication" (final state, note the space) - Done, but some flights in the file were duplicates
- "creating flights timeout" (final state) - The file was parsed, but creating its flights timed out. See logs for details using status call
- "partial" (final state) - Reserved. Savvy does not currently report it: a file in which only some flights could be read is reported as "failure". Treat it as final if you see it.

#### Upload errors

Both V2 endpoints return errors as JSON with `status` set to `Error` and a human-readable `message`. This is not the borescope API's [error format](#errors), and there is no machine-readable code.

```json
{ "status": "Error", "message": "You are not authorized to access this resource" }
```

The 403 messages are:

- `You are not authorized to access this resource`: Request Upload URL, when the aircraft does not exist or the user does not own it.
- `This API token does not allow engine data uploads`: the token does not have the `engine_data_upload` permission.
- `You are not authorized to upload files for this aircraft`: the user owns the aircraft but the token does not cover it.
- `You are not authorized to access this file`: Check Upload Status, when the file belongs to an aircraft the user cannot upload engine data to.

| HTTP status | When |
|---|---|
| 400 | Request Upload URL only: `filename` is missing, or the file type is rejected (the message says why). |
| 403 | The token does not have the `engine_data_upload` permission, or does not cover the aircraft. Also, for Request Upload URL, when the aircraft does not exist or the user does not own it (including shared aircraft); and for Check Upload Status, when the file belongs to an aircraft the user cannot upload engine data to. |
| 404 | The token is missing or unknown (`API Token not provided` or `API Token not found`), or, for Check Upload Status, there is no file with that ID (`File not found`). |
| 500 | Savvy could not create the upload URL or start processing. Try again later. |

## Borescope Image Management API

This API supports mobile applications that guide aircraft mechanics and owners through capturing standardized borescope inspection images. It handles offline image capture in hangars and syncs data when WiFi becomes available.

### Overview

The borescope inspection workflow follows a 12-view per cylinder protocol:

1. **Offline capture**: App captures images following the 12-view protocol per cylinder
2. **File management**: Auto-names files according to Savvy's naming spec
3. **Backend sync**: Upload to Savvy backend when WiFi is available

Every borescope endpoint takes a POST, with fields either form-encoded or in a JSON body (`Content-Type: application/json`). The token goes in the `token` field. Steps 2 to 4 need a token with the `borescope_upload` permission, and step 6 needs `borescope_analysis`. The token must cover the aircraft.

#### Twins

An image set holds the images of one engine. For a twin, create one image set per engine and give each its [`engine_position`](#3-create-borescope-image-set). Number each engine's cylinders from 1 to the engine's cylinder count: the right engine's cylinders are 1 to 6 in the right engine's image set, not 7 to 12. The image set's engine position is what tells the two engines' cylinders apart.

### 1. Get User's Aircraft

Use the existing [Get Aircraft](#get-aircraft-endpoint) endpoint with `include_shared=true` to retrieve every aircraft the authenticated user can upload borescope images to. That includes aircraft shared with them as a co-owner or through their service center, not just aircraft they own.

The borescope endpoints below accept any aircraft in that list. For an aircraft the user cannot upload borescope images to, or that the token does not cover, they return 403 with error code `forbidden`.

---

### 2. Get Borescope Image Sets for Aircraft

Retrieve all borescope image sets associated with a specific aircraft.

```bash
curl -X POST https://apps.savvyaviation.com/api/borescope/image-sets/ \
  --form "token=YOUR_API_TOKEN" \
  --form "aircraft_id=AIRCRAFT_ID"
```

**Response:**

```json
{
  "image_sets": [
    {
      "bis_id": 42,
      "date": "2025-06-15T10:30:00.123456+00:00",
      "title": "Borescope Inspection - 2025-06-15 - 1523.4 hrs",
      "engine_position": "single",
      "status": "in_progress",
      "images": [
        {
          "image_id": 187,
          "cylinder": 1,
          "view_slug": "piston-crown"
        }
      ]
    }
  ]
}
```

| Field | Description |
|---|---|
| `bis_id` | The image set's ID. |
| `date` | When the image set was created (ISO 8601). |
| `title` | The image set's name in Savvy. Sets created through this API are named from the inspection date and Hobbs hours (see [Create Borescope Image Set](#3-create-borescope-image-set)). |
| `engine_position` | Which engine the images are of: one of the [engine positions](#engine-positions). Image sets created in the Savvy web app carry one too. |
| `status` | See the statuses below. |
| `images` | The images uploaded so far. `view_slug` is one of the [borescope views](#borescope-views). |

**Image Set Statuses:**

| Status | Description |
|---|---|
| `in_progress` | The image set is being built. Images can only be uploaded while in this status. |
| `analysis_requested` | All images have been uploaded and the owner has requested analysis. A support ticket has been created. No further uploads are allowed. |
| `report_sent` | Analysis is complete and the report has been delivered to the owner. |

---

### 3. Create Borescope Image Set

Initialize a new borescope image set for an aircraft.

**Required fields:**

| Field | Description |
|---|---|
| `token` | API authentication token |
| `aircraft_id` | The aircraft to create the image set for |

**Optional fields:**

| Field | Description |
|---|---|
| `inspection_date` | Date of the inspection (ISO 8601 format) |
| `hobbs_hours` | Hobbs meter reading at time of inspection |
| `engine_position` | Which engine the images are of: one of the [engine positions](#engine-positions) below. Defaults to `single` when omitted or empty. Any other value is refused with 400 `validation_error`. |

#### Engine positions

| Value | Use for |
|---|---|
| `single` | A single-engine aircraft. |
| `left` | The left engine of a conventional twin. |
| `right` | The right engine of a conventional twin. |
| `front` | The front engine of a centerline (push-pull) twin, such as a Cessna 337. |
| `rear` | The rear engine of a centerline (push-pull) twin. |

Savvy names the image set from the inspection date and Hobbs hours, for example "Borescope Inspection - 2025-06-15 - 1523.4 hrs", or "Borescope Inspection" when neither is sent. Both values are also kept as text in the image set's comments. Savvy does not check their format.

The endpoint reads no other fields. Anything else you send (for example a title, Tach hours, a cylinder count, notes, who submitted it, or a client-side ID) is ignored and not stored. Each call creates a new image set: Savvy does not detect a retried request, so if a call may have succeeded, list the image sets before creating another.

Savvy records the name of the token used to create the image set and shows it to the aircraft's owner and to Savvy's analysts as "Uploaded via". This name is the one given when the token was created; for a token from a [request link](#requesting-a-token-from-your-app), it is `app_name`. The name is copied onto the image set, so it stays there if the token is revoked later. Savvy shows it as the name of a token, not as a verified company, so give tokens a name the owner will recognise, for example "Jug Scope - Feathered Edge".

```bash
curl -X POST https://apps.savvyaviation.com/api/borescope/create-image-set/ \
  --form "token=YOUR_API_TOKEN" \
  --form "aircraft_id=AIRCRAFT_ID" \
  --form "inspection_date=2025-06-15" \
  --form "hobbs_hours=1523.4" \
  --form "engine_position=left"
```

**Response:**

```json
{
  "bis_id": 42
}
```

---

### 4. Get Signed S3 URL for Image Upload

Request a pre-signed S3 URL for uploading a specific borescope image. The image set must be in `in_progress` status.

If an image already exists for the given `cylinder` and `view` combination, the endpoint returns an error. To overwrite an existing image, set `force` to `true`. The `other` view is exempt from this check — multiple "other" images can be uploaded per cylinder without using `force`.

See [Borescope Views](#borescope-views) for the list of valid `view` values.

`cylinder` is the cylinder's number on its own engine, from 1 to the engine's cylinder count (see [Twins](#twins)). When Savvy knows how many cylinders the aircraft's engines have, a higher number is refused with 400 `validation_error`, for example "cylinder must be at most 6, the number of cylinders on each engine of this aircraft".

```bash
curl -X POST https://apps.savvyaviation.com/api/borescope/request-upload-url/ \
  --form "token=YOUR_API_TOKEN" \
  --form "bis_id=BIS_ID" \
  --form "cylinder=1" \
  --form "view=piston-crown" \
  --form "filename=N123_CYL1_piston-crown.jpg" \
  --form "content_type=image/jpeg" \
  --form "force=false"
```

**Response (success):**

```json
{
  "upload_url": "https://s3.amazonaws.com/bucket/...",
  "image_id": 187,
  "expires_at": "2025-06-15T11:30:00.123456+00:00"
}
```

**Response (duplicate, when `force` is not `true`):**

```json
{
  "error": "duplicate_view",
  "message": "An image for cylinder 1, view piston-crown already exists. Use force=true to override."
}
```

**Response (wrong status):**

```json
{
  "error": "invalid_status",
  "message": "Image set is not in_progress. Cannot upload images."
}
```

The pre-signed URL expires after one hour.

---

### 5. Upload Borescope Image to S3

Upload the actual image file using the pre-signed URL from step 4. Send the same `Content-Type` you gave as `content_type` in step 4, or S3 refuses the upload.

```bash
curl -X PUT "UPLOAD_URL_FROM_STEP_4" \
  -H "Content-Type: image/jpeg" \
  --data-binary @/path/to/image.jpg
```

A successful upload returns HTTP 200.

---

### 6. Request Analysis

Submit a completed borescope image set for analysis. This transitions the image set status from `in_progress` to `analysis_requested` and creates a support ticket. The token needs the `borescope_analysis` permission.

**Required fields:**

| Field | Description |
|---|---|
| `token` | API authentication token |
| `subject` | Ticket subject line |
| `body` | Ticket body / client comments |
| `aircraft_id` | The aircraft the images belong to |
| `borescope_image_set_id` | The specific image set to analyze |

**Optional fields:**

| Field | Description |
|---|---|
| `priority` | `N` (normal, the default) or `U` (urgent). Any other value is refused with `validation_error`. |
| `priority_explanation` | Why this priority was chosen, at most 255 characters |

The ticket belongs to the aircraft's owner. Its first post is your `body`, with up to two lines in front of it, in this order:

1. When the user is not the owner (for example a co-owner or a service center): "Analysis requested by" and the user's name.
2. When the image set was created through this API: a line naming the token that created it, for example `Images uploaded with the API token "Jug Scope - Feathered Edge".`

```bash
curl -X POST https://apps.savvyaviation.com/api/borescope/request-analysis/ \
  --form "token=YOUR_API_TOKEN" \
  --form "subject=Annual borescope inspection N123" \
  --form "body=Please review cylinder 3 closely, rough running noted." \
  --form "aircraft_id=AIRCRAFT_ID" \
  --form "borescope_image_set_id=BIS_ID" \
  --form "priority=U" \
  --form "priority_explanation=Rough running on cylinder 3"
```

**Response:**

```json
{
  "status": "analysis_requested",
  "ticket_id": 5012,
  "ticket_url": "/tickets/5012/"
}
```

`ticket_url` is a path on `https://apps.savvyaviation.com`.

---

### Borescope Views

Each cylinder has 12 standardized views. The `view` parameter in API requests must use the **slug** value.

| View Name | Slug |
|---|---|
| Piston Crown | `piston-crown` |
| Exhaust Valve Head | `exhaust-valve-head` |
| Exhaust Valve Seat | `exhaust-valve-seat` |
| Exhaust Valve Stem & Guide | `exhaust-valve-stem` |
| Intake Valve Head | `intake-valve-head` |
| Intake Valve Seat | `intake-valve-seat` |
| Intake Valve Stem & Guide | `intake-valve-stem` |
| Cylinder Wall 12 | `cylinder-wall-12` |
| Cylinder Wall 3 | `cylinder-wall-3` |
| Cylinder Wall 6 | `cylinder-wall-6` |
| Cylinder Wall 9 | `cylinder-wall-9` |
| Other | `other` |

### Errors

The borescope API endpoints return errors in this format:

```json
{
  "error": "error_code",
  "message": "Human-readable description of what went wrong."
}
```

| Error Code | HTTP Status | Description |
|---|---|---|
| `validation_error` | 400 | A required field is missing or has an invalid value |
| `validation_error` | 500 | Request Upload URL only: Savvy could not create the upload URL ("Failed to generate upload URL"). Try again later. |
| `invalid_token` | 401 | The token is missing, unknown or revoked. There is no separate code for a revoked token. |
| `forbidden` | 403 | The token does not allow this action (for example, requesting analysis without `borescope_analysis`), the token does not cover the aircraft, or the user cannot upload borescope images to it |
| `not_found` | 404 | The requested resource (aircraft, image set, etc.) was not found |
| `method_not_allowed` | 405 | The request was not a POST |
| `invalid_status` | 409 | The image set is not in the required status for this operation |
| `duplicate_view` | 409 | An image already exists for this cylinder/view combination (use `force=true` to overwrite) |

The other endpoints report errors differently: see [Get Aircraft](#get-aircraft-endpoint) and the [File Upload API errors](#upload-errors).

### OpenAPI Specification

The full machine-readable API specification is available at [openapi.yaml](openapi.yaml).

## Bruno API Examples

Bruno is an API client that allows you to save and share API requests. The following Bruno files are available for testing the SavvyAviation API:

### Get Aircraft

- [Get Aircraft.bru](bruno/Get%20Aircraft.bru) - Get a list of aircraft for the authenticated user

### V2 Upload API

- [Request Upload URL.bru](bruno/Request%20Upload%20URL.bru) - Request an S3 presigned URL for uploading a file
- [Upload File Direct to S3.bru](bruno/Upload%20File%20Direct%20to%20S3.bru) - Upload a file directly to S3 using the presigned URL
- [Check Upload Status.bru](bruno/Check%20Upload%20Status.bru) - Check the status of a file upload

### Borescope Image Management

- [Get Borescope Image Sets.bru](bruno/Get%20Borescope%20Image%20Sets.bru) - Get all borescope image sets for an aircraft
- [Create Borescope Image Set.bru](bruno/Create%20Borescope%20Image%20Set.bru) - Create a new borescope image set
- [Get Signed Upload URL (Borescope).bru](bruno/Get%20Signed%20Upload%20URL%20(Borescope).bru) - Get a pre-signed S3 URL for uploading a borescope image
- [Upload Borescope Image to S3.bru](bruno/Upload%20Borescope%20Image%20to%20S3.bru) - Upload a borescope image directly to S3
- [Request Borescope Analysis.bru](bruno/Request%20Borescope%20Analysis.bru) - Submit a borescope image set for analysis

## Support

Report errors with the API, documentation or request help by opening a technical support ticket on SavvyAviation.com. You'll need an account to do this.
