# Consumer Profile Management

The Consumer Profile Management (CPM) API stores a consumer's payment methods, addresses, and communication methods (email, phone) with J.P. Morgan under one `consumerProfileId`, so you can charge returning consumers without keeping card or bank details in your own systems. Supported payment methods are cards, ACH (eCheck), SEPA, BACS, Apple Pay, Google Pay, and Paze; availability varies by region.

For additional information, refer to the [Consumer Profile Management API documentation](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Foverview.md)

## When to Use

- Offer a one-click or returning-customer checkout without storing card or bank details yourself
- Reduce PCI DSS scope by keeping card data with J.P. Morgan
- Keep one consumer record — several payment methods, addresses, and contacts — that Online Payments, Checkout, and Commerce Center can all use

If you only need to swap a card number for a token, use Tokenization instead (see `tokenization.md`). Online Payments and Checkout can also create a profile as part of a payment (see `online-payments.md` and `checkout.md`); this reference covers managing profiles directly through the CPM API.

## Authentication

Authentication is handled by the merchant's auth module (set up via the `jpm-oauth` skill). Import `getAccessToken` (or your language's equivalent) from that module and use it as `Authorization: Bearer <token>` on every CPM API call. Do **not** reimplement OAuth here — the auth module already caches tokens correctly per JPM guidance.

## Base URLs

| Env | URL | Env var |
|-----|-----|---------|
| CAT | `https://profiles-api-test.merchant.jpmorgan.com/api/v2/mmp` | `JPM_CPM_URL` |
| PROD | `https://profiles-api.merchant.jpmorgan.com/api/v2/mmp` | `JPM_CPM_URL` |

CPM has its own host, separate from the `api-ms` host shared by Online Payments, 3DS, and Account Updater. The CAT URL above is the one the collection uses; the API specification lists `https://cat-profiles-api.merchant.jpmorgan.com/api/v2/mmp` instead. If the merchant's RM provides a different host, use that.

## Integration Notes

- **Headers are camelCase.** Send `merchantIdentifier` (required) and a fresh UUID in `requestIdentifier`, not the `merchant-id` / `request-id` that Online Payments, Tokenization, and Account Updater use. A repeated request ID is rejected (`MP_REQ_PROF_003`).
- **A profile needs a payment method.** `POST /consumer-profiles` fails without at least one entry under `profilePaymentMethod` (`MP_REQ_PYMT_001`), and a profile can only hold payment methods the merchant ID is entitled to.
- **What to store.** Persist `consumerProfileId` and each `paymentMethodId` against your customer record. There is no lookup by your own customer ID, and `externalConsumerProfileIdentifier` isn't returned in responses.
- **Paying with a profile.** CPM has no payment endpoint. Send `paymentMethodType.consumerProfile.consumerProfileId` (required) and `paymentMethodId` (optional; picks which stored method to charge) in an Online Payments `POST /payments`. The profile must be `ACTIVE`. Samples: the "00 Runbook / 11 Consumer Profile Management" and "CIT-MIT / MC-TLID / Consumer Profile CIT to MIT" groups in `online-payments.md`.
- **Defaults can't be deleted.** Make another payment method or communication method the default before deleting the current one. Deleting a profile only marks it for deletion; the response is `ACCEPTED`.
- **Notifications.** Profile events (`Created`, `PaymentMethodCreated`, `PaymentMethodDeleted`) arrive as `consumerProfileNotification` events — wire the receiver with the `jpm-notifications` skill.
- **CAT smoke test.** With a card from the Online Payments testing page: create a profile, authorize a payment with it through Online Payments, add a second card and make it the default, delete the first card, then delete the profile.

## Relevant Documentation

#### Optimization & Protection

##### Consumer Profile Management

- [Consumer profile management](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Foverview.md) Supported regions and currencies, and the steps to set up and manage profiles.
- [Consumer profiles](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Fconsumer-profile.md) Ways to create a profile, required fields, and how the default payment method is chosen.
- [Payment methods](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Fpayment-method.md) Supported payment methods by region and card brand.
- [Communication methods](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Fcommunication-method.md) Email and phone records on a profile.
- [Addresses](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Faddresses.md) Shipping and billing addresses on a profile.
- [Testing](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Ftesting.md) CAT testing requirements; test cards are on the Online Payments testing page.

###### How To

- [Manage a consumer profile](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Fhow-to%2Fmanage-a-consumer-profile.md) Create, update, retrieve, and delete a profile.
- [Manage payment methods for a consumer profile](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Fhow-to%2Fmanage-payment-method-for-consumer-profiles.md) Add, update, set default, delete, and retrieve 3-D Secure status.
- [Manage addresses for a consumer profile](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Fhow-to%2Fmanage-consumer-profile-address.md) Add, update, and delete addresses.
- [Manage communication methods for a consumer profile](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fconsumer-profile-management%2Fhow-to%2Fmanage-communication-method-for-consumer-profile.md) Add, update, set default, and delete emails and phones.

###### API reference

- [Consumer Profile Management API](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Fconsumer-profile%2Fconsumer-profile-oas.md) OpenAPI specification: servers, endpoints, headers, and schemas.
- [Consumer Profile Management response codes](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Fconsumer-profile%2Fconsumer-profile-response-codes.md) `responseStatus` values and the `MP_*` codes by HTTP status.

#### Online Payments

- [Consumer profile management](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Fonline-payments%2Fcapabilities%2Fonline-payments%2Fpayment-enhancements%2Fconsumer-profile-management.md) Creating a profile during a payment, and paying with a stored profile.

---

## Sample Requests

Use these sample requests to understand how to interact with the Consumer Profile Management API. When generating code use these examples as a reference. They are the calls the API accepts, so if a documentation page shows a different path, header, or body shape, follow the collection.

<!-- requests-sync:start -->

_Generated by `scripts/sync-request-refs.mjs`. Edits inside this section are overwritten._


### [Consumer Profile Management (folder root)](https://github.com/jpmorgan-payments/api-collections/tree/refs/heads/main/merchant-services/Consumer%20Profile%20Management)

| Request | Method | Endpoint |
| --- | --- | --- |
| [Add Address (secondary)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Add%20Address%20%28secondary%29.bru) | POST | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/addresses` |
| [Add Address](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Add%20Address.bru) | POST | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/addresses` |
| [Add Communication Method](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Add%20Communication%20Method.bru) | POST | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/communication` |
| [Add New Payment Method (PAZE)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Add%20New%20Payment%20Method%20%28PAZE%29.bru) | POST | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/payment-methods` |
| [Add New Payment Method](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Add%20New%20Payment%20Method.bru) | POST | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/payment-methods` |
| [Create Profile (ACH)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Create%20Profile%20%28ACH%29.bru) | POST | `{{consumerprofile_url}}/consumer-profiles` |
| [Create Profile (Card)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Create%20Profile%20%28Card%29.bru) | POST | `{{consumerprofile_url}}/consumer-profiles` |
| [Create Profile (Google_Pay)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Create%20Profile%20%28Google_Pay%29.bru) | POST | `{{consumerprofile_url}}/consumer-profiles` |
| [Create Profile (Paze)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Create%20Profile%20%28Paze%29.bru) | POST | `{{consumerprofile_url}}/consumer-profiles` |
| [Create Profile (SEPA)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Create%20Profile%20%28SEPA%29.bru) | POST | `{{consumerprofile_url}}/consumer-profiles` |
| [Delete Address (background)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Delete%20Address%20%28background%29.bru) | DELETE | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/addresses/{{consumerprofileaddressid2}}` |
| [Delete Email Communication Method (background)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Delete%20Email%20Communication%20Method%20%28background%29.bru) | DELETE | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/communication/{{consumerprofilecomemailid}}` |
| [Delete Payment Method (background)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Delete%20Payment%20Method%20%28background%29.bru) | DELETE | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/payment-methods/{{consumerprofilepymntID2}}` |
| [Delete Phone Communication Method (background)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Delete%20Phone%20Communication%20Method%20%28background%29.bru) | DELETE | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/communication/{{consumerprofilecomphoneid}}` |
| [Delete Profile](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Delete%20Profile.bru) | DELETE | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}` |
| [Health check for Consumer Profile API](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Health%20check%20for%20Consumer%20Profile%20API.bru) | GET | `{{consumerprofile_url}}/healthcheck` |
| [Retrieve Profile](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Retrieve%20Profile.bru) | GET | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}` |
| [Update Address](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Update%20Address.bru) | PATCH | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/addresses/{{consumerprofileaddressid}}` |
| [Update Communication Method (by id)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Update%20Communication%20Method%20%28by%20id%29.bru) | PATCH | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/communication/{{consumerProfileCommunicationId}}` |
| [Update Communication Method (defaultemail)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Update%20Communication%20Method%20%28defaultemail%29.bru) | PATCH | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/communication/{{consumerprofilecomemailid}}/default` |
| [Update Communication Method (defaultphone)](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Update%20Communication%20Method%20%28defaultphone%29.bru) | PATCH | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/communication/{{consumerprofilecomphoneid}}/default` |
| [Update Payment Method to Default](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Update%20Payment%20Method%20to%20Default.bru) | PATCH | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/payment-methods/{{consumerprofilepymntID}}/default` |
| [Update Profile](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Update%20Profile.bru) | PATCH | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}` |
| [Update a Payment Method](https://github.com/jpmorgan-payments/api-collections/blob/refs/heads/main/merchant-services/Consumer%20Profile%20Management/Update%20a%20Payment%20Method.bru) | PATCH | `{{consumerprofile_url}}/consumer-profiles/{{consumerprofileid}}/payment-methods/{{consumerprofilepymntID}}` |

<!-- requests-sync:end -->

## Common Pitfalls

- Accepting a `consumerProfileId` from the browser at payment time — resolve it server-side from the signed-in customer, or one customer can charge another's stored payment method.
- Forgetting to delete the profile when the customer deletes their account (GDPR / right to be forgotten).
- Mixing CPM profile IDs with Tokenization tokens — they're different namespaces. Pick one model for stored credentials and stick with it.
