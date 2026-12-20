# How far can web push reach without a native app?

Research for issue #11. Read on 2026-12-20. Every claim has a source tag; the sources are listed at the end. Claims marked **unverified** could not be confirmed on a primary page.

## TL;DR

- Web push works in every current desktop browser (Chrome, Edge, Firefox, Safari on macOS 13+) and in Chrome, Firefox and Samsung Internet on Android, with no app install. [B1]
- On iPhone and iPad it works **only** after the user adds Cadence to the Home Screen as a web app (iOS/iPadOS 16.4+), and only if our manifest sets `display: standalone` or `fullscreen`. A normal Safari tab on iOS cannot get web push. [W2][B1]
- Every browser makes the user grant permission, and the request should come from a click. Once the user blocks it, the site cannot ask again. [M2][F1][D3]
- Delivery is best effort. A message is queued only until its TTL expires, and on desktop nothing arrives while the browser is fully closed. [D1][D2]
- **Verdict: email stays the default out-of-app channel. Web push is an opt-in extra**, mainly for desktop Instructors and Admins. It's not worth building before email and the in-app Notification Feed work.

## Support matrix

| Platform / browser | Web push? | From version | Conditions | Source |
| --- | --- | --- | --- | --- |
| Chrome desktop (Win/macOS/Linux/ChromeOS) | Yes | 42 | `applicationServerKey` (VAPID) required. Nothing arrives while Chrome is fully closed | [B1][D2] |
| Edge desktop | Yes | 17 | Same as Chrome | [B1] |
| Firefox desktop | Yes | 44 | `subscribe()` needs a user gesture from Firefox 72. Silent pushes are quota-limited | [B1][M1] |
| Safari macOS | Yes | Safari 16 on macOS 13 Ventura+ | Needs a user gesture. Every push must show a notification or the subscription is revoked. No Apple Developer account needed | [W1][B1] |
| Chrome Android | Yes | Same as Chrome ("mirror" in MDN data) | Android wakes the browser to deliver | [B1][D2] |
| Firefox Android | Yes | 48 | Needs a user gesture from Firefox Android 79 | [B1] |
| Samsung Internet | Yes | Same as Chrome ("mirror") | — | [B1] |
| Android WebView (in-app browsers) | **No** | — | — | [B1] |
| Safari iOS / iPadOS, browser tab | **No** | — | — | [B1][W2] |
| iOS / iPadOS Home Screen web app | Yes | 16.4 | Must be added to the Home Screen, manifest `display` = `standalone`/`fullscreen`, prompt from a user gesture | [W2][B1] |
| Third-party browsers on iOS (Chrome/Edge/Firefox) | Only through a Home Screen web app | 16.4 | Since 16.4 these browsers can offer Add to Home Screen from the Share menu. Push then runs in the WebKit web app | [W2] |
| iOS in the EU | Yes (Home Screen web apps kept) | 17.4 | Apple planned to drop Home Screen web apps in the EU, then reversed that before 17.4 shipped. The reversal is **only partly verified** (see below) | [A2] |

FCM's own JS SDK support table lists Cloud Messaging as supported on Edge (17+, "except mobile"), Firefox, Chrome, iOS Safari and Safari. [FB3]

## iOS / iPadOS details

- Web push came to Home Screen web apps in iOS/iPadOS 16.4. A web app "that has been added to the Home Screen can request permission to receive push notifications", provided the request comes "in response to direct user interaction". [W2]
- The site needs a web app manifest "with its display member set to standalone or fullscreen". Without one, the Home Screen icon is just a bookmark that opens in the browser. [W2]
- No Apple Developer Program membership is needed. If our server restricts outbound push endpoints, it must allow `*.push.apple.com`. [W1][W2]
- Users manage permission per web app in Settings. Notifications follow Focus modes. The Badging API (`setAppBadge`) works. [W2]
- Practical consequence: an iPhone Student who uses Cadence in Safari can't get push until they find Share → Add to Home Screen and open Cadence from there. The Knock tutorial's own example tells iPhone users "you must install the app first". [K1]
- **Declarative Web Push** (iOS/iPadOS 18.4, macOS 15.5) sends notifications without needing a service worker and doesn't penalize failed displays. [W3] I could not confirm from a primary page whether it works in a plain Safari tab on iOS or still needs a Home Screen web app (**unverified**). FCM doesn't document support for it either (**unverified**), so it doesn't change the Knock+FCM plan.
- **EU.** Apple's DMA support page now mentions only alternative browser engines and the browser choice screen, not Home Screen web apps. [A1] The announcement that Apple would remove Home Screen web apps in the EU, and its reversal ("continue to offer the existing Home Screen web apps capability in the EU… built directly on WebKit"), are published on Apple's developer pages, but I only saw them in search results. I couldn't fetch the page, so treat this as **partly verified**. [A2] I found no later change.

## Permission prompt rules

- **Secure context.** `Notification.requestPermission()` and `PushManager.subscribe()` work only in secure contexts (HTTPS). [M2][M3]
- **User gesture.**
  - MDN: the request "should be made in response to user interaction", and browsers "will explicitly disallow notifications not triggered in response to a user gesture". [M2][M3]
  - Firefox 72+ (desktop) and Firefox Android 79+ need a gesture. Without one, "Prompts without interaction will only show a small icon in the url bar". [F1][B1]
  - Safari needs "an explicit user gesture". [W1][W2]
- **Chrome's quiet UI.**
  - Chrome automatically enrolls sites with very low Accept rates in a quieter permission UI. Enrollment can apply on desktop only or on mobile only. [C1]
  - Chrome 98+ shows a permission "chip" next to the padlock rather than a big bubble. If a site keeps re-requesting, it risks being auto-blocked and getting Chrome 80's "quiet messaging". [C2]
  - Sites that make abusive requests are also put in the quiet UI from Chrome 84. I saw this only in search results; the Chromium blog was not fetchable, so it is **partly verified**. [C5]
- **Chrome auto-revocation (Oct 2025).** On Android and desktop, Chrome removes notification permission from sites with "very low user engagement and a high volume of notifications". It "does not revoke notifications for any installed web apps". [C3]
- **Chrome push rate limits (from Jan 2026).** Only sites that send many low-engagement pushes are affected. Their limit is "no less than 1000 per minute", and sends above it get HTTP 429. Nearly all sites are unaffected. [C4]
- **Acceptance data.** In Firefox's study, ~99% of prompts went unaccepted (48% actively denied). When prompts followed a user interaction, the first-time allow rate rose to 52–56%. [F1]
- **Best practice.**
  - Ask when the benefit is obvious, not on page load.
  - Use a "double permission" pattern: first show our own dialog, and only call the browser prompt after the user says yes. [D3][C1]
- **Denied is permanent from the site's side.**
  - "if the user blocks the permission request, your web app can't ask for permission again". Only the user can undo it, in browser settings. [D3]
  - `Notification.permission === "denied"` should stop all further prompting. [M2]
  - JavaScript can't revoke a granted permission either. [K1]
- **Visible-only pushes.**
  - Chrome and Edge reject `subscribe()` unless `userVisibleOnly: true`. [M3]
  - Safari revokes the subscription if a push doesn't show a notification. [W1]
  - Firefox puts silent pushes under a quota. [M1]
  - So web push can only show notifications; it can't trigger silent background sync.

## Service worker and app requirements

- To receive push, the page needs an active service worker. [M1]
- FCM requires a file named `firebase-messaging-sw.js` "in the root of your domain". [FB1]
- The Knock tutorial puts it in `public/` and registers it with scope `/`. [K1]
- For Cadence (React Router), `public/` already exists and is served from the site root, so `public/firebase-messaging-sw.js` is served at `/firebase-messaging-sw.js`. This is our repo layout, not a vendor claim.
- **HTTPS.** "The FCM SDK is supported only in pages served over HTTPS." [FB1]
- **Localhost in development.**
  - `http://localhost`, `*.localhost` and `127.0.0.0/8` count as secure contexts, so service workers and the Push/Notification APIs run on `react-router dev` at `http://localhost:5173`. [M4]
  - Firebase's docs don't mention localhost, so it's **unverified** whether FCM itself documents dev on localhost. Push delivery needs no inbound connection to the dev machine, because the browser pulls messages from its own push service. [D1]
  - In practice it should work, but confirm it with a spike.
- **Background delivery.**
  - On Android the OS wakes the browser.
  - On desktop, "the only time a push won't be received is when the browser is completely closed". [D2]

## Delivery is best effort

- The browser vendor's push service queues a message while the device is offline, until the message's TTL expires. Urgency hints let the service save battery by delivering only high-priority messages. [D1]
- None of the primary sources I read promise delivery. [D1][D2][C4]
- Subscriptions can be invalidated or expire (`pushsubscriptionchange`). [M1]
- FCM fires `onRegistered` again on a Firebase Installation ID change or a `pushsubscriptionchange`. [FB1]
- Knock can automatically remove tokens that bounce, but you have to opt in. By default we remove dead tokens ourselves. [K2]

## Knock + FCM: what it concretely requires

Knock: "Knock does not have a first-party web push channel. Instead, you'll use FCM to send messages to a user's browser." [K1] To set it up:

1. **Firebase project.**
   - Create a Firebase project and a web app config. Knock's tutorial uses six `NEXT_PUBLIC_FIREBASE_*` values. [K1]
   - Generate a VAPID key pair under Project settings → Cloud Messaging → Web configuration → **Web Push certificates**. [FB1]
2. **Knock FCM channel.**
   - Add an FCM push channel in Knock with the Firebase **project ID** and the full **service account JSON**. [K2]
   - Keep the channel ID; the client needs it. [K1]
3. **Service worker.**
   - Add `public/firebase-messaging-sw.js`. It initializes Firebase and messaging; the tutorial notes you may have to hard-code the Firebase config in it. [K1]
   - Notification-type messages (Knock's default) are shown automatically in the background. Data-only messages need `onBackgroundMessage` and a payload override, which takes them out of Knock's template preview. [K1]
4. **Client flow, on a button click.**
   - `Notification.requestPermission()`.
   - Get the FCM identifier with `getToken(messaging, { vapidKey, serviceWorkerRegistration })`.
   - Save it with `knock.user.setChannelData({ channelId, channelData: { tokens: [token] } })`. [K1]
   - When the user turns push off, clear the token. If other devices are registered, filter this one out of the list instead. [K1]
5. **Foreground.** While Cadence is open, `onMessage` plus `registration.showNotification` shows the notification. [K1]

Limits and risks this adds:

- **Two vendors and two consoles** (Firebase and Knock), plus a service account JSON secret. [K1][K2]
- **Deprecation drift.**
  - Firebase now marks `getToken()` deprecated: "Use Firebase Installation IDs, as this method will be removed in a future release." The replacement is `register()` + `onRegistered()`, and it delivers a Firebase Installation ID. [FB1][FB2]
  - Knock's tutorial and channel data still use FCM **tokens** (`tokens: string[]`). Its FCM page doesn't mention FIDs. [K1][K2]
  - Whether Knock accepts an FID in `tokens` is **unverified**. Check this with Knock before building.
- **iOS still needs the Home Screen install**, whatever the vendor. FCM doesn't remove that requirement. [K1][W2]
- **Knock's `webpush` overrides** exist, but the docs only describe them as "Webpush specific overrides". [K2]
- Knock's FCM page states no rate, payload or device-count limits. [K2]

## Verdict

Web push is a credible **secondary, opt-in** channel for Cadence, not the default:

- **Coverage.** It reaches desktop users on all major browsers and Android users on Chrome, Firefox and Samsung Internet. It does **not** reach iPhone or iPad users unless they install Cadence to the Home Screen, and most Students won't. [B1][W2]
- **Reach is shaped by the user and the browser.** It requires an explicit, gesture-driven opt-in that most users refuse when asked cold. A denial is permanent from the site's side. Chrome may hide, quiet or auto-revoke the permission. [F1][D3][C1][C3]
- **Not reliable enough for important messages.** It's best effort, expires with its TTL, and isn't delivered while the desktop browser is closed. Refund outcomes and Team Admin actions shouldn't rely on it alone. [D1][D2]
- **Setup cost.** With Knock it means Firebase, VAPID keys, a root service worker and token lifecycle management, and the FCM registration API is mid-deprecation. [K1][FB1]

**Recommendation.**

- Make **email the default out-of-app channel** and the in-app Notification Feed the primary surface.
- Offer web push later as an opt-in per Notification category, prompted from a clear "Turn on browser notifications" button in notification settings, never on page load.
- Treat it as a convenience on top of email, not a replacement for it.

## Could not verify

- Whether Declarative Web Push on iOS 18.4+ works without a Home Screen install, and whether FCM or Knock support it.
- The exact text of Apple's EU Home Screen web app reversal (seen only in search results, page not fetched).
- Chrome 84's abusive-notification quiet UI. The Chromium blog was unreachable; this is seen only in search summaries.
- Whether Knock's FCM channel accepts Firebase Installation IDs in place of deprecated FCM tokens.
- Whether Firebase officially documents FCM web working on `http://localhost` (the browser side is confirmed secure-context by MDN).
- Apple's developer doc "Sending web push notifications in web apps and browsers". Its body didn't load, so WebKit blog posts are used for Apple facts instead.
- Real-world opt-in rates beyond Firefox's 2019 study.

## Sources

- [B1] MDN browser-compat-data, `api/PushManager.json`: https://github.com/mdn/browser-compat-data/blob/main/api/PushManager.json
- [M1] MDN, Push API: https://developer.mozilla.org/en-US/docs/Web/API/Push_API
- [M2] MDN, `Notification.requestPermission()`: https://developer.mozilla.org/en-US/docs/Web/API/Notification/requestPermission_static
- [M3] MDN, `PushManager.subscribe()`: https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe
- [M4] MDN, Secure contexts: https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts
- [W1] WebKit blog, "Meet Web Push" (Safari 16, macOS Ventura): https://webkit.org/blog/12945/meet-web-push/
- [W2] WebKit blog, "Web Push for Web Apps on iOS and iPadOS" (16.4): https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/
- [W3] WebKit blog, "Meet Declarative Web Push": https://webkit.org/blog/16535/meet-declarative-web-push/
- [A1] Apple Developer, "Update on apps distributed in the European Union": https://developer.apple.com/support/dma-and-apps-in-the-eu/
- [A2] Apple Developer, Home Screen web apps in the EU (reversal notice, March 2024). Seen in search results via https://developer.apple.com/de/support/dma-and-apps-in-the-eu/ and Apple's DMA compliance summary https://www.apple.com/legal/dma/DMA-MARCH-2024.pdf; WebKit bug https://bugs.webkit.org/show_bug.cgi?id=268643 (partly verified)
- [F1] Mozilla, "Restricting notification permission prompts in Firefox": https://blog.mozilla.org/futurereleases/2019/11/04/restricting-notification-permission-prompts-in-firefox/
- [C1] Chrome for Developers, "Adding notification permission data to CrUX": https://developer.chrome.com/blog/notification-permission-data-in-crux
- [C2] Chrome for Developers, "Permissions request chip": https://developer.chrome.com/blog/permissions-chip
- [C3] Google/Chromium blog, "Reducing notification overload… automatic notification permission" (Oct 2025): https://blog.google/chromium/automatic-notification-permission/
- [C4] Chrome for Developers, "Increasing web push notification value with rate limits": https://developer.chrome.com/blog/web-push-rate-limits
- [C5] Chromium blog, "Introducing quieter permission UI for notifications" (Chrome 80) and "Protecting Chrome users from abusive notifications" (Chrome 84): https://blog.chromium.org/2020/01/introducing-quieter-permission-ui-for.html , https://blog.chromium.org/2020/05/protecting-chrome-users-from-abusive.html (not fetchable; search summary only)
- [D1] web.dev, "Push notifications overview": https://web.dev/articles/push-notifications-overview
- [D2] web.dev, "Push notifications FAQ": https://web.dev/articles/push-notifications-faq
- [D3] web.dev, "Permission UX": https://web.dev/articles/push-notifications-permissions-ux
- [FB1] Firebase, "Get started with FCM in Web apps": https://firebase.google.com/docs/cloud-messaging/web/get-started (also https://firebase.google.com/docs/cloud-messaging/js/client)
- [FB2] Firebase JS API reference, `@firebase/messaging`: https://firebase.google.com/docs/reference/js/messaging
- [FB3] Firebase, JS SDK supported environments: https://firebase.google.com/support/guides/environments_js-sdk
- [K1] Knock, "Sending web push notifications with FCM": https://docs.knock.app/tutorials/sending-web-push-notifications-with-fcm
- [K2] Knock, Firebase Cloud Messaging integration: https://docs.knock.app/integrations/push/firebase
- Related: vendor choice in `docs/research/notification-vendor.md` on branch `research/notification-vendor`.
