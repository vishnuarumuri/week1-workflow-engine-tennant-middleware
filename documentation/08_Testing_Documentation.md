# 8. Testing Documentation

## Environment
Record actual Node.js, MongoDB, Redis, operating system, and Postman versions used.

## Test cases

| ID | Scenario | Expected result |
|---|---|---|
| TC-01 | Health check, dependencies available | 200 |
| TC-02 | Protected route without API key | 401 |
| TC-03 | Protected route with invalid API key | 401 |
| TC-04 | Protected route with valid active key | 200 |
| TC-05 | Request with revoked key | 401 |
| TC-06 | Request with expired key | 401 |
| TC-07 | Key belongs to suspended tenant | 403 |
| TC-08 | Tenant exceeds configured quota | 429 |
| TC-09 | Admin route without admin token | 401 |
| TC-10 | Admin creates tenant and key | 201 |
| TC-11 | One tenant attempts another tenant's resource | 403 or 404, based on endpoint policy |

## Evidence
For each executed test, record:
- Date and environment
- Request method and URL
- Relevant headers/body (mask all secrets)
- Actual HTTP status and response
- Pass/fail result
- Screenshot or exported Postman result

Do not claim a test passed until it has been run. Never include raw API keys, admin tokens, or pepper values in screenshots or reports.
