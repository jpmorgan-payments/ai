# Notifications API — Reference

> Authoritative contract lives on PDP. Refer to the [Notifications API documentation](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Foverview.md).
> Use the [Notifications Bruno collection](https://github.com/jpmorgan-payments/api-collections/tree/main/merchant-services/Notifications)
> for supported API requests, headers, payloads, and responses. Confirm base URL and exact shapes
> against the live PDP docs when in doubt.

## Base URL (never hardcode)

Read the base URL (host only) from an environment variable — this is the CAT environment endpoint:

```env
# Notifications API host for CAT (scheme + host, no trailing slash).
JPM_NOTIFICATIONS_API_URL=https://mns-aws-cat.jpmchase.com
```

Resolve request paths from the live PDP documentation or the Notifications Bruno collection. Do not
hardcode a path version in generated code.

## Authentication

Reuse the `getAccessToken()` auth module from `jpm-oauth`. Configure the Bruno collection with the
token and CAT base URL; do not print or persist tokens in generated artifacts.

## Operations Not in the Bruno Collection

The pasted Bruno collection does not include these PDP operations. Refer to the linked PDP pages for
their request and response schemas; do not duplicate those schemas here.

| Operation | Service endpoint | PDP reference |
| --- | --- | --- |
| Retrieve webhook-verification status | `GET /v1/subscriptions/verifications/{requestId}` | [Webhook verification](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fwebhook-verification.md) |
| Retrieve stored notifications (by ID or filters) | `GET /v1/notifications/{notificationId}` or `GET /v1/notifications` | [Retrieve notifications](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fhow-to%2Fretrieve-notifications.md) |

### Request Guidance for Uncovered Operations

- **Verification status:** use the `requestId` returned when creating or updating the subscription; a
  subscription remains unavailable for POST, PUT, and DELETE while its verification is pending.
- **Stored notifications:** retrieve by notification ID (from webhook delivery or notification list),
  or filter by `startdate` and `enddate` (`YYYY-MM-DD` format), plus optional `status` (`SENT`,
  `FAILED`, or `PENDING`). Follow `nextPageURL` for pagination. See the linked PDP documentation
  for the complete request and response contract.

---

## Notification Types

Refer to the [Notification types](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fnotification-types.md)
documentation for the authoritative list of types, sub-types, channel availability, and limited
availability notes. Do not duplicate the notification catalog in this project.

Use the relevant Bruno subscription request after choosing types and sub-types from PDP.

## Relevant Documentation

##### Notifications

- [Notifications](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Foverview.md) Find out how to get real-time updates for your payment transactions with J.P. Morgan's Notifications API, available through the Payments Developer Portal.
- [Notification types](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fnotification-types.md) Review the types of payment notifications you can receive through J.P. Morgan's Notifications API on the Payments Developer Portal.
- [Notification responses](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fnotification-responses.md) Learn how to set up the Notifications API to receive real-time responses on transactions through J.P. Morgan's Payments Developer Portal.
- [Public keys](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fpublic-keys.md) Discover how to use a public key to verify J.P. Morgan callback notifications through the Notifications API on Payments Developer Portal.
- [Security preferences](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fsecurity-preferences.md) Learn what security preferences you can implement to receive notifications securely through J.P. Morgan's Notifications API on Payments Developer Portal.
- [Webhook verification](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fwebhook-verification.md) Understanding how webhook verification works and how to find the status of a subscription using the request ID to see the verification results.
- [Testing](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Ftesting.md) Use our test environment for the J.P. Morgan Notifications API to generate notification and subscription responses on the Payments Developer Portal.

###### How To

- [Subscribe to notifications](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fhow-to%2Fsubscribe-to-notifications.md) Learn how to subscribe to a variety of payment-related notifications through the Notifications API on J.P. Morgan's Payments Developer Portal.
- [Retrieve notifications](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fdocs%2Fcommerce%2Foptimization-protection%2Fcapabilities%2Fnotifications%2Fhow-to%2Fretrieve-notifications.md) Learn how to retrieve payment-related notifications through the Notifications API on J.P. Morgan's Payments Developer Portal.

##### Notifications

- [Notifications](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Fnotifications%2Fnotifications-oas.md)
- [Notifications response codes](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Fnotifications%2Fresponse-codes1.md) Discover the Notifications API response codes and their possible causes to help you understand when subscriptions and notifications have been processed.
- [Notifications changelog](https://developer.payments.jpmorgan.com/api/llm-content?path=en%2Fapi%2Fcommerce%2Foptimization-protection%2Fnotifications%2Fchangelog.md) Stay updated with the latest versions and enhancements to the Notifications API. Review the changelog for spec and documentation updates in one place.
