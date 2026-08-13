# Payment API Test Scenarios

## Requirement

Payment API should allow a registered customer to make a valid payment and reject invalid payment requests.

## Test Scenarios

1. Verify that a registered customer can make a successful payment with valid payment details.
2. Verify that payment is rejected when mandatory payment details are missing.
3. Verify that payment is rejected when an invalid payment amount is provided.
4. Verify that payment is rejected for an invalid customer/account.
5. Verify that payment is rejected when invalid payment credentials are provided.
6. Verify that the API returns the expected response for a successful payment.
7. Verify that the API returns an appropriate error response for an invalid payment request.
8. Verify that a successful payment is correctly recorded in the database.
