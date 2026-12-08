# Duga Digital Data Manager API Conversions Tag

A server-side Google Tag Manager tag that sends conversions to Google Ads, Google Analytics and Campaign Manager 360 through Google's [Data Manager API](https://developers.google.com/data-manager/api).

## Before you start

- The tag runs in a **server** container.
- It authenticates with the service account your tagging server runs as, using the `https://www.googleapis.com/auth/datamanager` scope. Enable the Data Manager API in that Google Cloud project and give the service account access to every destination account. Google's guide: [Set up API access](https://developers.google.com/data-manager/api/get-started/set-up-access).
- Every event must carry at least one user identifier (email, phone or address) or ad identifier (for example a GCLID). Without one, the API rejects the event with `NO_IDENTIFIERS_PROVIDED`.

## How it works

The tag runs in one of two modes, depending on the event data.

- **Online mode.** When the event data contains `destinations`, the tag sends `destinations` and `events` from the event data as they are, as a complete Data Manager API request.
- **Offline mode.** Otherwise the tag builds the request itself: destinations come from the tag settings, and the event comes from the event data (`ecommerce`, `user_data` and so on), the optional Firestore document and the override fields.

Each destination is sent as its own request, so one failing destination doesn't stop the others. The tag reports success when at least one destination accepts the event.

## Consent

The tag decides whether to send user data, ad identifiers and the client ID in this order:

1. The live `x-ga-gcs` value on the event.
2. The `gcs` value stored in the Firestore document, for offline events matched to a web session.
3. The **When no consent signal is available** setting:
   - **Treat as denied** (default): user data, ad identifiers and client ID are not sent.
   - **Use the Ad user data field**: they are sent only when **Ad user data** resolves to `CONSENT_GRANTED`. Map it to a variable holding the consent you captured in store or in your CRM.
   - **Treat as granted**: they are always sent. Only choose this if consent was collected for every event the tag sends.

When ad storage is denied, click identifiers are also removed from the landing page URL sent to Google Ads and CM360.

## Fields

- **Destination platform and conversion details**: one row per destination (Google Ads, Google Analytics or CM360), with account ID, login ID and conversion ID.
- **Validate only**: the API validates the request but doesn't record the conversion. Use it for testing.
- **Event source**: `WEB`, `APP`, `IN_STORE`, `PHONE` or `OTHER`.
- **Common data override**: overrides conversion value, currency, event timestamp, transaction ID, event name, client ID or user ID.
- **Consent settings**: the fallback setting above, plus the **Ad user data** and **Ad personalisation** values sent with each event.
- **Ad identifiers override**: GCLID and DCLID.
- **Device information**: when ticked, sends the IP address from the override field or the Firestore document, only with ad storage consent.
- **User data override**: email, phone and address. Email addresses and phone numbers are normalised and hashed with SHA-256; values that are already SHA-256 hashes are sent as they are. An address is only sent when first name, last name, country and postal code all have a value.
- **User properties override**: customer type and customer value bucket.
- **Items data override**: maps the event's item fields to the API's item fields, plus the optional **Merchant product ID map** (see below).
- **Additional event parameters**, **Additional user properties** and **Custom variables**: extra values sent with the event. Additional event parameters whose value resolves to empty are skipped.
- **Firestore variable**: optional, see below.

## Optional: Firestore document

Point **Firestore variable** at a variable that returns the Firestore document stored for this user during their web session. The tag uses its fields to fill in values the event doesn't have: click identifiers (`gclid`, `gbraid`, `wbraid`, `dclid`), `sessionAttributes`, UTM parameters, `landing_page_url`, `page_referrer`, `user_agent`, `ip_address`, `client_id`, `user_id`, `email`, `phone_number` and the consent string `gcs`. Leave it empty if you don't use Firestore.

## Optional: merchant product ID map

**Merchant product ID map (JSON)** takes a JSON array such as:

```json
[{"idvariant": "123-red", "mcid": "MERCH-1"}]
```

For each item with both `item_id` and `item_variant`, the tag looks up `item_id-item_variant` and sends the matching `mcid` as the item's merchant product ID. Items without a variant, or without a match, are left as they are. When the field is empty, nothing changes.

## Support

Report problems in this repository's Issues.

## Licence

Apache 2.0. See [LICENSE](LICENSE).
