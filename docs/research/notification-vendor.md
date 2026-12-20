# Which hosted notification vendor fits Cadence?

Research for issue #10. Sources were read on **2026-12-20**. Prices and free-tier limits change, so every figure below is what the vendor's page said that day.

Only primary sources were used: each vendor's own pricing page and docs. Anything the primary source didn't confirm is marked **Unverified**.

## What Cadence needs

- A free tier that works for development (must-have).
- A headless Notification Feed API: list a user's Notifications, an unread count, mark read and seen. We build the UI ourselves.
- Triggering from a Node server, by SDK or REST.
- Per-user auth for the feed in production. The server must be able to mint a token for any user id, because the DevUI panel switches users.
- Email and web push as channels in the same workflow. Email is the main out-of-app channel; web push is opt-in.
- Per-user preferences stored by the vendor, per category × per channel. Cadence has three categories: Refunds, Discussion and Team.
- Fan-out to a group, because one Notification goes to every Platform Admin.
- Pricing beyond the free tier.

## Comparison

| | Knock | Novu Cloud | MagicBell | Courier | SuprSend |
|---|---|---|---|---|---|
| **Free tier** | 10,000 messages/mo; unlimited workflows and channels; feed retention unlimited [K1] | 10,000 workflow runs/mo; **5 workflows**; Inbox retention 30 days [N1] | 1,000 deliveries/mo, and in-app counts as a delivery [M1] | 10,000 sends/mo [C1] | 10,000 notifications/mo; **no preferences** and no digest/batching on Free [S1] |
| **Headless feed API** | REST `GET /v1/users/{id}/feeds/{channel}` with `meta.unread_count`/`unseen_count`; single and batch seen/read [K2][K3] | `@novu/js`: `notifications.list`, `count`, `read`, `seen`, `seenAll`, `readAll` [N2] | REST v2: `GET /notifications`, `/notifications/unread/count`, mark read/seen, single or all [M2] | `courier-js`: `getMessages`, `getUnreadMessageCount`, `read`, `readAll` [C2][C3] | `@suprsend/web-sdk` feed client: `fetch`, badge/unread in `meta`, `markAsSeen`/`markAsRead`/`markAllAsRead`/`markBulkAsSeen` [S2] |
| **Feed auth** | RS256 JWT signed locally with a signing key (`sub` = user id); "enhanced security mode" enforces it [K4] | Subscriber token minted by API call `novu.subscribers.tokens.create({}, userId)`; HMAC is deprecated [N3] | HS256 JWT signed locally with the project secret (`user_external_id`, `api_key`) [M3] | Scoped JWT minted by API call `POST /auth/issue-token` (`user_id:<id> inbox:read:messages …`) [C4] | ES256 JWT signed locally with a signing key (`entity_id`); "enhanced security mode" enforces it [S3] |
| **Node trigger** | `POST /v1/workflows/{key}/trigger` [K5] | `@novu/api` `novu.trigger(...)` / `POST /v1/events/trigger` [N4] | `POST /v2/broadcasts` [M4] | `POST /send` [C5] | Node SDK (see [S4]) |
| **Web push** | **No first-party web push.** Use FCM web (VAPID) as the push channel [K6] | Via FCM webpush or Pushpad (no native VAPID found) [N5][N6] | **Native** (VAPID keys; client PUTs the `PushSubscription`) [M5] | Via FCM / OneSignal; browser setup not documented (partly **unverified**) [C6] | **Native** (VAPID + SuprSend service worker; `webpush.registerPush()`) [S5] |
| **Email** | Yes, `email` channel type [K7] | Yes (provider page not fetched) | SES, Mailgun, SendGrid, SMTP [M6] | Yes, `email` in preference routing [C7] | Yes (provider page not fetched) |
| **Prefs model** | `categories` × `channel_types` (also per workflow), stored per user [K8] | Global and per-workflow × channel; **no categories** [N7] | Categories × channels [M7] | Subscription topics × channel routing [C7] | Categories × channels, but **only on Business** ($250) [S1][S6] |
| **Group fan-out** | Objects + subscriptions (trigger on the object, Knock fans out and dedupes); Audiences [K9][K10] | Topics (up to 100k subscribers) [N8] | Broadcast `recipients` up to 1,000 [M4] | Lists/audiences via broadcast [C8] | Lists + broadcast (broadcast must use a promotional category) [S1][S7] |
| **First paid tier** | Starter **$250/mo**: 50k messages, then $0.005 each [K1] | Pro **$30/mo**: 30k runs, then $1.20/1k; 20 workflows; 90-day retention [N1] | Startup **$249/mo**: 50k deliveries, then $0.0025 each [M1] | Business **pay-as-you-go**: $0.005/send from the first send [C1] | Essentials **$100/mo**: 50k; prefs still excluded. Business $250/mo includes prefs [S1] |

## Notes per vendor

### Knock

- **Free tier.** "$0 / month", "up to 10,000" messages sent. A message is "A single message delivered to a single user on a single channel". The plan includes unlimited workflows, delivery channels, stored profiles and team members, and **Feed retention "Unlimited"**. Preferences, batching and the Feed API are "Yes" on Free. Starter is $250/mo for 50,000 messages, then $0.005 each. [K1]
  - Note: one Notification sent to in-app plus email counts as 2 messages. This is inferred from the per-channel definition in [K1].
- **Feed API.** `GET /v1/users/{user_id}/feeds/{channel_id}` returns `entries`, `meta` (`total_count`, `unread_count`, `unseen_count`) and cursor `page_info`. It can filter on `status` and `workflow_categories`. From the client, the docs say to "use your publishable key along with a user token". [K2] Mark state per message with `PUT/DELETE /v1/messages/{id}/seen|read`, or in batch with `POST /v1/messages/batch/seen|read|unseen|unread`. [K3] A bulk per-channel status update is also listed in the API reference. [K11] Real-time updates come over a WebSocket `new-message` event that carries the updated badge counts. [K12]
- **Auth.** Your backend signs a JWT with the private signing key using **RS256**. `sub` = user id; `iat`/`exp` are recommended; optional `grants`. "Enhanced security mode" makes Knock "reject requests from the client using your public API key that do not include a signed user token". `@knocklabs/node` has a `signUserToken` helper; the default lifetime is 3600 s. Signing is local, so there's no network call and any user id works, which suits the DevUI. [K4]
- **Web push.** "Knock does not have a first-party web push channel. Instead, you'll use FCM to send messages to a user's browser." [K6] The supported push providers are APNs, FCM, Expo, Amazon SNS and OneSignal. [K7]
- **Preferences.** A PreferenceSet has `categories`, `workflows`, `channel_types` and `channels`. Categories and workflows can each nest `channel_types`, which gives a per-category × per-channel grid. Unset values default to `true`. [K8]
- **Fan-out.** "Knock will handle the fan-out of the workflow trigger to the object itself and to all subscribed recipients." Recipients are deduplicated. [K9] A `platform-admins` object with each Platform Admin subscribed fits this directly. Audiences (static or dynamic) also exist, but they trigger on audience *entry* or broadcasts, so they don't fit a transactional fan-out. [K10]

### Novu Cloud

- **Free tier.** "Free forever, not a trial": 10,000 workflow runs/mo, no subscriber cap, **5 workflows**, Inbox feed retention 30 days, 2 environments, 3 team members, digest windows up to 24 h. Pro is **$30/mo** for 30,000 runs, then $1.20 per 1k, with 20 workflows and 90-day retention. Team is $250/mo. [N1] ("Active channels: 2" on Free sits in the *Agents* section of the table, so it does not seem to limit notification channels. The page doesn't define it.)
  - **Watch:** Cadence has six Notifications. At one workflow per Notification, that is over the Free limit of 5.
- **Feed API.** The `@novu/js` client has `notifications.list` (filters: read, seen, archived, tags…), `notifications.count` (never cached), `read`/`unread`, `seen`, `seenAll`, `readAll`, archive, and events such as `notifications.unread_count_changed` and `unseen_count_changed`. [N2]
- **Auth.** A server route creates a subscriber token with `novu.subscribers.tokens.create({}, user.id)` (`@novu/api`, secret key). The client uses `tokenEndpoint`/`getToken`. "HMAC encryption (`subscriberHash` and `contextHash`) is deprecated". Production can require tokens and returns `403 subscriber_token_required` without one. Token lifetime is **not stated**. Minting a token is a network call to Novu. [N3]
- **Trigger.** `novu.trigger({ workflowId, to })` or `POST https://api.novu.co/v1/events/trigger`. To send to a topic, use `to: { type: "Topic", topicKey }`. [N4]
- **Web push.** The push providers are FCM, Expo, APNS, OneSignal, Push Webhook, Pusher Beams and Pushpad. [N5] The FCM page says "Desktop notifications for websites can be sent using FCM webpush". [N6] No native VAPID provider was found.
- **Preferences.** Three levels: workflow defaults, subscriber global, and subscriber per-workflow, each per channel. The page mentions **no categories, groups or tags**. [N7] Category-level prefs would have to be built from per-workflow prefs (**unverified** whether tags can group them).
- **Fan-out.** Topics: "A separate workflow event is created for each subscriber whose subscription passes". Up to 100,000 subscribers per topic. [N8]

### MagicBell

- **Free tier.** Builder is "$0 /month", "1,000 Deliveries/mo.", 1 project, unlimited users. A delivery is counted per channel: "100 users … all receive it in_app, but only 50 receive an email" = 150 deliveries. Startup is **$249/mo** for 50,000 deliveries, then $0.0025 each. [M1]
- **Feed API.** v2 user endpoints: `GET /notifications`, `GET /notifications/unread/count`, `POST /notifications/read` (all), `POST /notifications/seen` (all), and per-id read/unread/seen/archive. A dedicated *unseen* count endpoint was **not found**. [M2]
- **Auth.** A user JWT "must be signed with your project's Secret Key using the HS256 algorithm". It carries `user_external_id` and/or `user_email`, plus `api_key`. Signing is local. [M3]
- **Trigger/fan-out.** `POST /v2/broadcasts` with `recipients` (1–1,000 users or filters), `category`, `topic`, and per-channel overrides. [M4] Workflows exist, but the docs found describe only webhook-triggered workflows. An API-triggered workflow is **unverified**. [M8]
- **Web push.** Native. You set up a VAPID key pair, and the client saves the `PushSubscription` endpoint and keys with `PUT /v2/channels/web_push/tokens`. [M5]
- **Email.** Through Amazon SES, Mailgun, SendGrid, SMTP or Ping Email. [M6]
- **Preferences.** `GET/PUT /channels/user_preferences` (user JWT) stores a list of categories, each with channels and an `enabled` flag. [M7]

### Courier

- **Free tier.** Developer plan: 10,000 sends/mo. Business is pay-as-you-go at **$0.005 per send, "including the first 10,000"**. Enterprise is custom. [C1]
- **Feed API.** `courier-js` `CourierClient({ userId, jwt })` provides `inbox.getMessages()` (filters: tags, archived, read/unread), `getUnreadMessageCount()`, `getUnreadCounts(...)`, `read`/`unread`/`open`/`archive`, `readAll()`, and a socket with message events. [C2] The custom-inbox guide confirms list, unread count, mark read, mark all read and real-time. [C3] There is no separate "seen" state (it uses read/opened). This is **unverified** as a definite absence.
- **Auth.** The backend calls `POST https://api.courier.com/auth/issue-token` with the API key, the scope `user_id:<id> inbox:read:messages inbox:write:events`, and an `expires_in`. "Omitting it mints a token that never expires". Node: `client.auth.issueToken(...)`. Minting is a network call. [C4]
- **Web push.** There is no first-party web push. The push providers are APNs, FCM, Expo, OneSignal, Airship, SNS, Pusher Beams, Pusher, MagicBell, Pushbullet, Beamer and NowPush. [C6] Which of them reach browsers is **not stated on the primary page fetched**.
- **Preferences.** Subscription topics, grouped into sections. Each topic has a default (OPTED_IN / OPTED_OUT / REQUIRED) and per-user `custom_routing` channels (email, inbox, push…), set with `PUT /users/{user_id}/preferences/{topic_id}`. [C7]
- **Fan-out.** Lists and audiences: "a list or audience send fans out for you". [C8]

### SuprSend

- **Free tier.** $0, 10,000 notifications/mo, 30-day logs, and SuprSend branding in the in-app feed. "Unlock all features for 30 days trial, after which account transitions to Free Plan." On **Free and Essentials ($100/mo)**, the pricing table lists Channel Preferences, Categories & Sub-category preferences, Batching and Digest as **"Not included"**. They are "Included" only on **Business ($250/mo)**. Lists and Broadcast to List are included on Free; Dynamic Lists are an add-on. [S1]
- **Feed API.** `suprSendClient.feeds.initialize()`, `fetch()`, `markAsSeen`, `markAsRead`, `markAllAsRead`, `markBulkAsSeen`, `resetBadgeCount`, and a socket for real-time. [S2]
- **Auth.** An ES256 JWT with `entity_type: "subscriber"`, `entity_id` = distinct id, and `exp`. "Enhanced security mode" rejects requests without one. Signing is local. [S3]
- **Web push.** Native. You pass `vapidKey` to the SDK, serve `/serviceworker.js` (it imports SuprSend's worker), and call `webpush.registerPush()`. [S5]
- **Preferences.** Categories (with sections) × channels, plus global channel preferences. [S6]
- **Fan-out.** Lists and broadcast, but per the docs a broadcast must use a promotional category [S7]. Cadence's fan-out is transactional, so this needs more checking (**unverified**).

### Others considered

Engagespot was considered, but its pricing page returned 404 and it wasn't researched further. OneSignal is push/in-app-message oriented and has no per-user feed API in scope here, so it wasn't researched.

## Recommendation: Knock

1. **Its free tier covers all of development.** It has unlimited workflows, unlimited feed retention, and preferences included. Novu's Free plan caps workflows at 5 (we have 6) and keeps the feed for 30 days. MagicBell's 1,000 deliveries (in-app counted) is tight. SuprSend leaves preferences out of Free.
2. **Its preferences model matches ours exactly.** `categories.{refunds|discussion|team}.channel_types.{in_app_feed|email|push}` is the per-category × per-channel grid we asked for, stored by Knock. Novu has no categories.
3. **Feed auth works with the DevUI.** The RS256 user token is signed locally (`signUserToken` in `@knocklabs/node`), so the server can mint one for any user id when the DevUI switches users, with no network call. Enhanced security mode enforces it in production.
4. **The headless REST feed API is complete.** It has `unread_count` and `unseen_count` in `meta`, single and batch read/seen, and filtering by `workflow_categories`.
5. **The "every Platform Admin" fan-out is first-class.** Subscribe the admins to an object, trigger the workflow on the object, and Knock fans out and dedupes.

**Trade-offs to accept:**

- Web push must go through FCM (Firebase project + VAPID key + service worker). Since web push is opt-in and secondary, this is acceptable.
- The first paid tier is a $250/mo jump, and billing counts each channel as a message.

**Runner-up: Novu Cloud.** Pro costs $30/mo, it has topics, and web push works through FCM or Pushpad. Pick it if cost after the free tier matters more than a category-level preferences model and a 6+ workflow free tier.

## Sources

- [K1] https://knock.app/pricing (fetched raw HTML; WebFetch was blocked for knock.app)
- [K2] https://docs.knock.app/api-reference/users/feeds/list_items
- [K3] https://docs.knock.app/api-reference/messages
- [K4] https://docs.knock.app/in-app-ui/security-and-authentication
- [K5] https://docs.knock.app/api-reference/workflows/trigger
- [K6] https://docs.knock.app/tutorials/sending-web-push-notifications-with-fcm
- [K7] https://docs.knock.app/integrations/push/overview (push providers); https://docs.knock.app/mapi-reference/channels/list (channel types incl. `email`, `push`, `in_app_feed`; email providers not individually verified)
- [K8] https://docs.knock.app/preferences/overview
- [K9] https://docs.knock.app/concepts/subscriptions
- [K10] https://docs.knock.app/concepts/audiences
- [K11] https://docs.knock.app/reference (bulk channel message status, `/api-reference/channels/bulk/update_message_status`)
- [K12] https://docs.knock.app/in-app-ui/api-overview
- [N1] https://novu.co/pricing
- [N2] https://docs.novu.co/platform/sdks/javascript
- [N3] https://docs.novu.co/platform/inbox/prepare-for-production
- [N4] https://docs.novu.co/platform/workflow/trigger-workflow
- [N5] https://docs.novu.co/platform/integrations/push
- [N6] https://docs.novu.co/platform/integrations/push/fcm , https://docs.novu.co/platform/integrations/push/pushpad
- [N7] https://docs.novu.co/platform/concepts/preferences
- [N8] https://docs.novu.co/platform/concepts/topics
- [M1] https://www.magicbell.com/pricing
- [M2] https://www.magicbell.com/docs/api/reference
- [M3] https://www.magicbell.com/docs/api/authentication/user
- [M4] https://www.magicbell.com/docs/api/reference (broadcasts)
- [M5] https://www.magicbell.com/docs/channels/web_push
- [M6] https://www.magicbell.com/docs/channels/email
- [M7] https://www.magicbell.com/docs/api/reference (user_preferences), https://www.magicbell.com/docs/libraries/magicbell-js
- [M8] https://www.magicbell.com/workflows
- [C1] https://www.courier.com/pricing
- [C2] https://www.courier.com/docs/sdk-libraries/courier-js-web
- [C3] https://www.courier.com/docs/in-app/build-a-custom-inbox
- [C4] https://www.courier.com/docs/in-app/authenticate-users
- [C5] https://www.courier.com/docs/send/routing
- [C6] https://www.courier.com/docs/external-integrations/push/intro-to-push , https://www.courier.com/docs/external-integrations/push/firebase-fcm
- [C7] https://www.courier.com/docs/recipients/preferences/model
- [C8] https://www.courier.com/docs/platform/users/lists
- [S1] https://www.suprsend.com/pricing
- [S2] https://docs.suprsend.com/docs/js-inapp-feed
- [S3] https://docs.suprsend.com/docs/client-authentication
- [S4] https://docs.suprsend.com/docs/node-trigger-workflow-from-api (not fetched directly)
- [S5] https://docs.suprsend.com/docs/js-webpush
- [S6] https://docs.suprsend.com/docs/user-preferences
- [S7] https://docs.suprsend.com/docs/workvibe-app-guide
