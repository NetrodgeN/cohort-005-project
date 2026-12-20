# Knock is the notification vendor

Cadence sends Notifications through Knock, a hosted vendor, rather than self-hosting or building our own delivery. We picked Knock over Novu Cloud because Novu's free plan allows only 5 workflows, which is below our six Notifications, and keeps the feed for just 30 days. Knock's free tier covers development, its user tokens are signed locally (RS256) so they work with any DevUI-selected user, its preferences are category × channel, and its headless feed API lets us build the Notification Feed UI ourselves.

## Consequences

- If we outgrow the free tier (10k messages a month, with each channel counted separately), the next plan is $250/mo, compared with $30/mo on Novu. We accept this cost cliff.
- Knock has no web push of its own. Web push would need a Firebase (FCM) project and a service worker, and that sign-up waits until we decide whether web push is a channel.
