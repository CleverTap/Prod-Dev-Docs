---
title: Get Variables API
excerpt: >-
  Learn how to use the Get Variables API to get the variables and values that a
  user receives, including the A/B test variant details for that user.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# Overview

The Get Variables API retrieves variables and their values for the current user or device. The response reflects the value the user would receive in your app. It accounts for variable defaults, Segment-targeted overrides, and the variant of any live A/B test the user is assigned to.

Use this API to retrieve the value a user receives for a variable. You can also use it to find the A/B test variant that the user is in.

The API accepts the following optional parameters:

* `includeDefaults`: Includes variables that resolve to their default values.
* `includeABTests`: Returns the A/B tests the user qualifies for and the variant the user is assigned to. It also shows which of the returned values came from that variant.
* `variableNames`: Returns only the variables you name, which reduces the response payload.

# Method&#x20;

`POST`

# Base URL

```json
https://<region>.api.clevertap.com
```

To determine your region, refer to [Region Details](https://developer.clevertap.com/docs/common-api-components#region).

# Endpoint

```json
/1/getVars
```

# Example Request URL

```json
POST https://eu1.api.clevertap.com/1/getVars
```

# Header Parameters

Include the following headers in each request:

| Header Name              | Required | Description                |
| ------------------------ | -------- | -------------------------- |
| `X-CleverTap-Account-Id` | Yes      | Your CleverTap Account ID  |
| `X-CleverTap-Passcode`   | Yes      | Your CleverTap Passcode    |
| `Content-Type`           | Yes      | Must be `application/json` |

Refer to [Headers](https://developer.clevertap.com/docs/common-api-components#headers) for more details.

# Request Body Parameters

The following table lists the body parameters. Send either `identity` or `clevertapId` to identify the user.

| Parameter         | Type             | Required    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------- | ---------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `identity`        | string           | Conditional | An identity to recognize a unique user, such as the user's email address (for example, `user@example.com`). Required if you don't send `clevertapId`.                                                                                                                                                                                                                                                                                                                   |
| `clevertapId`     | string           | Conditional | The CleverTap Global Object ID for the user (for example, `a1B2c3D4e5F6g7H8i9J0k1L2m3N4o5P6`). Required if you don't send `identity`. If you send both `identity` and `clevertapId`, `clevertapId` takes precedence for the profile lookup. The API uses `identity` only for validation after the lookup.                                                                                                                                                               |
| `includeDefaults` | boolean          | No          | When `true`, includes variables that resolve to their default values. When `false`, omits them, including variables that you name in `variableNames`. Defaults to `false`.                                                                                                                                                                                                                                                                                              |
| `includeABTests`  | boolean          | No          | When `true`, the response includes an `abTests` array with every live A/B test the user qualifies for. Defaults to `false`.                                                                                                                                                                                                                                                                                                                                             |
| `variableNames`   | array of strings | No          | The names of the variables to return (for example, `["cta_color", "promo_banner"]`). You can send up to 100 names per request. An empty array (`[]`) has the same effect as omitting the parameter. Defaults to all variables. The `variableNames`filter reduces the `variables` object and the `variablesFromVariant` arrays. It doesn't change which A/B tests the user is evaluated for or which tests appear in `abTests`. Refer to [A/B Test Data](#ab-test-data). |

# Example Request

The following are sample requests to the _Get Variables_ API. Provide `identity` or `clevertapId`, but not both unless you intend `clevertapId` to take precedence.

```curl Using identity
curl -X POST "https://<region>.api.clevertap.com/1/getVars" \
-H "X-CleverTap-Account-Id: YOUR_ACCOUNT_ID" \
-H "X-CleverTap-Passcode: YOUR_PASSCODE" \
-H "Content-Type: application/json; charset=utf-8" \
-d '{"identity":"user@example.com","includeDefaults":false}'
```
```curl Using clevertapId
curl -X POST "https://<region>.api.clevertap.com/1/getVars" \
-H "X-CleverTap-Account-Id: ACCOUNT_ID" \
-H "X-CleverTap-Passcode: PASSCODE" \
-H "Content-Type: application/json; charset=utf-8" \
-d '{"clevertapId":"12345678","includeDefaults":false}'
```

The following is a sample request that returns A/B test details and fetches a subset of variables. The request includes one name, and a `typo_name` that doesn't match any variable for test purposes.&#x20;

```bash
curl -X POST "https://<region>.api.clevertap.com/1/getVars" \
  -H "X-CleverTap-Account-Id: YOUR_ACCOUNT_ID" \
  -H "X-CleverTap-Passcode: YOUR_PASSCODE" \
  -H "Content-Type: application/json" \
  -d '{"identity": "user@example.com", "includeDefaults": true, "includeABTests": true, "variableNames": ["cta_color", "cta_text", "promo_banner", "typo_name"]}'
```

## Query Parameters

This endpoint accepts no query parameters or path parameters.

# Response Body Parameters

The following table describes the response fields.

| Parameter                        | Type             | Description                                                                                                                                                                                                                                                           |
| -------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status`                         | string           | `success` or `fail`. The API returns `fail` for HTTP 4xx and 5xx errors. It also returns `fail` with HTTP 200 OK when the response has no `variables`, for example when the account has no live version.                                                              |
| `variables`                      | object           | A map of each variable name to the value the user receives. Each variable has one value, the same value the software development kit (SDK) delivers for the same user. Present when `status` is `success`.                                                            |
| `abTests`                        | array            | Present only when the request sets `includeABTests` to `true`. The array is empty (`[]`) when the user qualifies for no live A/B test, so your code needs no special case. Entries are sorted by `abTestId`.                                                          |
| `abTests[].abTestId`             | number           | The ID of the A/B test.                                                                                                                                                                                                                                               |
| `abTests[].abTestName`           | string           | The name of the A/B test, as configured on the Dashboard.                                                                                                                                                                                                             |
| `abTests[].variant`              | string           | The variant assigned to the user.                                                                                                                                                                                                                                     |
| `abTests[].variables`            | array of strings | Every variable that this A/B test experiments on, whichever variant the user is in. The list doesn't change with the `variableNames` filter.                                                                                                                          |
| `abTests[].variablesFromVariant` | array of strings | The variables in the `variables` object whose value comes from the assigned variant of this A/B test. Empty (`[]`) for users in the control group. When several concurrent A/B tests experiment on the same variable, only the test whose value is returned lists it. |
| `invalidVariables`               | array of strings | Present only when `variableNames` includes names that don't match any defined variable. The API still returns the valid remainder.                                                                                                                                    |
| `warning`                        | string           | Present when `identity` isn't one of the located profile's identities, for example "Given identity is not in device profile identities." The API still returns variables.                                                                                             |
| `error`                          | string           | A message that describes an evaluation error or a request error, for example "Profile not found."                                                                                                                                                                     |
| `code`                           | number           | The HTTP status code. Present in HTTP 4xx and 5xx error responses.                                                                                                                                                                                                    |

# Example Response

The following is a sample response for the first request:

```json
{
  "status": "success",
  "variables": {
    "cta_color": "red",
    "cta_text": "Buy today",
    "promo_banner": "on"
  }
}
```

The following is a sample response for the second request. The user qualifies for two concurrent A/B tests that both experiment on `cta_color`. The user is in Variant A of Test 10 and Variant B of Test 20. The API returns the value from Test 10 for `cta_color`.

```json
{
  "status": "success",
  "variables": {
    "cta_color": "red",
    "cta_text": "Buy today",
    "promo_banner": "on"
  },
  "abTests": [
    {
      "abTestId": 10,
      "abTestName": "Checkout CTA color",
      "variant": "A",
      "variables": ["cta_color", "cta_text"],
      "variablesFromVariant": ["cta_color", "cta_text"]
    },
    {
      "abTestId": 20,
      "abTestName": "Homepage revamp",
      "variant": "B",
      "variables": ["cta_color", "promo_banner"],
      "variablesFromVariant": ["promo_banner"]
    }
  ],
  "invalidVariables": ["typo_name"]
}
```

# Error Responses

The API returns errors in two ways. An evaluation error returns HTTP 200 OK with an `error` field. A request error returns an HTTP 4xx or 5xx status.

The following table describes the errors that the API returns:

| HTTP Status | Error Message                                                                         | Description                                                                                                                                                                                                                                                                                                             | Example Request Payload                                                                     |
| ----------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 200         | `"Profile not found."`                                                                | The profile for the `identity` or `clevertapId` doesn't exist. The API doesn't create a profile. The API evaluates the variables for an anonymous profile and returns them with `status` set to `success`. If you send `identity`, the response also includes a `warning`. Check the `identity` or `clevertapId` value. | `{"identity": "no-such-user"}`                                                              |
| 200         | `"No variables were found. Please ensure that you have a live version and retry."`    | The API couldn't evaluate the variables, for example because the account has no live version. The API returns no variables and sets `status` to `fail`. Check that the account has a live version of its variables, and retry.                                                                                          | A valid request for an account where variable evaluation fails                              |
| 400         | `"Failed to parse request."`                                                          | The API can't parse the request body, for example because the body isn't valid JSON, is empty, or includes a field that the API doesn't recognize. Send valid JSON that uses the documented parameters.                                                                                                                 | `{"fake": "property"}`                                                                      |
| 400         | `"Failed to process request."`                                                        | The API couldn't process the request before it evaluated the variables, for example because the `X-CleverTap-Account-Id` header value isn't a valid account ID. Check the header value, and retry the request.                                                                                                          | A request with a malformed account ID, for example the header `X-CleverTap-Account-Id: abc` |
| 400         | `"Too many variable names requested. A maximum of 100 names is allowed per request."` | The `variableNames` array contains more than 100 names. Send 100 names or fewer. Split a longer list across more than one request.                                                                                                                                                                                      | A request with more than 100 names in `variableNames`                                       |
| 401         | `"Invalid Credentials"`                                                               | The Account ID isn't found, or the Passcode is incorrect. Check the `X-CleverTap-Account-Id` and `X-CleverTap-Passcode` headers.                                                                                                                                                                                        | A request with an incorrect `X-CleverTap-Passcode` header                                   |
| 403         | `"API access has been temporarily suspended"`                                         | API access is suspended for the account. Contact CleverTap support.                                                                                                                                                                                                                                                     | Any request from an account with suspended API access                                       |
| 500         | `"Failed to process request"`                                                         | An unexpected internal failure occurred after the API authenticated the request. Retry the request later.                                                                                                                                                                                                               | An unexpected internal failure. No request payload reproduces it.                           |
| 503         | `"12 digit account ID mandatory."`                                                    | The `X-CleverTap-Account-Id` header is missing from the request. Add the `X-CleverTap-Account-Id` header.                                                                                                                                                                                                               | A request with no `X-CleverTap-Account-Id` header                                           |
| 503         | `"Please come back later"`                                                            | The service isn't ready, or the request timed out. Retry the request later.                                                                                                                                                                                                                                             | No request payload reproduces it. The service isn't ready, or the request stalls.           |

## Rate Limits

This API follows the same rate limits as other campaign APIs.

* It is 3 requests per second per account.
* If rate limits are exceeded, a 429 Too Many Requests error may occur.

## Backward Compatibility

A request that doesn't include `includeABTests` or `variableNames` returns a response with no new fields. Existing integrations need no changes.