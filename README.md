# OmniPulse

OmniPulse is a Flutter app for monitoring public social conversations, with a Python collection worker and a Supabase database. It includes executive briefings, a searchable feed, reply drafts, competitor share of voice, and spike alerts.

**Stack:** Flutter (Dart) · Python · Supabase · Firebase Cloud Messaging · Gemini

## Contents

- [Run the demo](#run-the-demo)
- [Connect a live workspace](#connect-a-live-workspace)
- [Daily Pulse](#daily-pulse)
- [Creator mode, Local Radar, and exports](#creator-mode-local-radar-and-exports)
- [Replies, crisis escalation, and morning briefings](#replies-crisis-escalation-and-morning-briefings)
- [Authorized video transcription](#authorized-video-transcription)
- [Run the worker](#run-the-worker)
- [Mobile push and web builds](#mobile-push-and-web-builds)

## Run the demo

```sh
flutter pub get
flutter run -d chrome
```

The demo opens a sample workspace for Bloom. Change the date range, filter the feed, draft a reply, and add or edit a tracked keyword. Demo keywords are saved to the device. Charts and alerts use sample conversations.

## Connect a live workspace

1. Create or choose a Supabase project. Apply the SQL in `supabase/migrations` through the SQL Editor or a linked CLI. The migration creates the data tables, owner-only policies, and Realtime publication entries.
2. Enable email/password sign-in in Supabase Auth. Set the Auth Site URL to the deployed web origin so confirmation links have a valid destination. Confirm new accounts by email and then sign in to the app.
3. Build or run Flutter with the project URL and **publishable** key. The key gives the app access subject to the signed-in user's database policies.

```sh
flutter run -d chrome --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

You can also copy `client.local.example.json` to `client.local.json`, set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in it, and run `flutter run -d chrome --dart-define-from-file=client.local.json`. Keep the server secret key in `backend/.env`.

### Continue with Google

Create a **Web application** OAuth client in Google Auth Platform for the Supabase project. Set its authorized redirect URI to `https://YOUR_PROJECT.supabase.co/auth/v1/callback`. In the Supabase dashboard, enable the Google sign-in provider and enter the client ID and secret there. Keep the Google client secret in Supabase. If your Google OAuth app is in testing mode, add the Google account you’ll use as a test user.

In Supabase **Authentication → URL Configuration**, allow the exact URL where you open the web app, such as `http://localhost:64554/` for the local Chrome build. For Android and iOS, add `com.example.ominipulse://auth/callback`. The mobile app opens Google in the system browser and resumes OmniPulse after sign-in.

```sh
flutter run -d chrome --web-port=64554 --dart-define-from-file=client.local.json
```

On the sign-in page, choose **Continue with Google** and confirm that the selected account opens the workspace. Use the same verified email address if you want to sign into your existing OmniPulse account. [Supabase Google sign-in setup](https://supabase.com/docs/guides/auth/social-sign-in/auth-google)

After signing in, add your brand and competitors from **Tracked Keywords**. Choose the platforms your worker can collect. Once the worker saves mentions, the app updates through Supabase Realtime and periodically refreshes. The app saves a snapshot of the latest report for use during connection loss.

### Collection, incidents, and team access

For an existing Supabase project that already has the initial workspace schema, apply the newer **OmniPulse incidents and workspaces** migration before deploying the updated ingestion worker. For a new project, apply both migrations in timestamp order. Each account keeps its existing data in its own workspace and can accept invitations to other workspaces.

- **Tracked Keywords** accepts up to eight aliases and eight exclusions per keyword. Collection status shows the last successful check and whether a collector found matches, failed, or is still waiting to run. The search budget gives unchecked terms priority.
- **Incidents** groups recent related spikes and shows source posts, activity counts, and the incident timeline. An editor can assign the incident and submit a draft. A reviewer or the owner can approve it or ask for changes. The team can copy an approved response.
- **Ask OmniPulse** compares collected volume, sentiment, or engagement over two periods. Select dates, a platform, or a keyword and use an optional phrase to narrow the evidence.
- **Team** manages in-app invitations by email, role, and workspace selection. The invited person accepts from their own signed-in Team page. Editors manage tracking and drafts, reviewers review drafts, and viewers read workspace data.
- **Review language** on a mention to correct its language or sentiment and record the context. Reviewed sentiment appears in reports. Use **Team → Copy language evaluation set** to export the team’s reviewed text and explanations as JSON.

## Daily Pulse

**Overview → Watch briefing** opens four story cards covering Pulse Score, the top positive post, what to watch, and competitor movement. Auto-open shows the first fresh briefing of the UTC day. Pause or turn off auto-open in Settings. Source links open the original posts. The score uses the most recent complete UTC day and weights sentiment, relative volume, and verified response speed. Missing inputs are left out, and score changes appear only when the two days have comparable inputs.

**Mentions Feed → Swipe triage** puts recommendation requests and other priority posts first. Swipe right to review a public reply on a connected platform or copy a draft, left to archive from triage, or up to open and assign an incident. Every action has a button alternative. The sentiment badge opens a quick correction. AI Trainer credit counts unique mentions a user has reviewed.

Daily rings reflect briefing completion, cleared priority mentions, and whether a provider confirmed a public reply within one hour of the incident opening. A day without incidents has no reply due. Copying a draft clears triage. Streaks appear in the header and Team Pulse. A seven-day brand health streak or a Pulse Score of at least 85 with at least 20 collected mentions unlocks a vertical PNG Flex Card.

**Street Pulse** shows topics, sounds, and recurring Pidgin phrases from sampled public posts for Accra and West African creator culture. It refreshes with the Radar worker when `OMNIPULSE_RADAR_ENABLED=1`. **Draft a post about this** offers three hooks for the workspace’s chosen brand voice. VIP alerts use collector-reported follower counts or verification. Creators with missing metadata can still appear in the feed.

Apply the Daily Pulse migration to enable shared triage, incident assignment, score data, and team progress. For the 7 p.m. Ghana time check-in, enable `OMNIPULSE_RITUAL_REMINDERS=1` in the delivery workflow and configure Firebase. Each person opts in from their personal workspace. The scheduled worker only sends when there are priority mentions waiting. When the migration is unavailable, the app can show a briefing and keep basic triage actions on the device.

## Creator mode, Local Radar, and exports

Turn on **Creator & personal brand mode** in Settings to simplify Overview and show high-engagement posts first. The Mentions Feed can hide likely spam or abuse using text cues and shows how many posts were hidden. Turn the filter off to see all loaded mentions.

**Local Radar** has preset feeds for Ghanaian fintech, Accra food and nightlife, and telecom complaints. Set the worker variable `OMNIPULSE_RADAR_ENABLED=1` to prefill the feeds from configured public collectors. Select **Add to watchlist** to follow a feed in your workspace. **Discover accounts** ranks public accounts by engagement on positive posts about your tracked topics. **Export report** on Overview or Competitors creates a branded PDF or editable PowerPoint for the selected date range.

## Replies, crisis escalation, and morning briefings

Apply the daily-workflows migration on the linked Supabase project. The delivery workflow uses `OMNIPULSE_DELIVERY_ENABLED=1`, the public HTTPS app URL in `OMNIPULSE_PUBLIC_URL`, and the server-only secret `OMNIPULSE_CHANNELS_JSON`. Locally, process the same queue with `python backend/main.py --actions-only`. The scheduled workflow checks every five minutes. Delivery history shows acceptance or failure, and a delivery with an unknown outcome requires checking the destination.

Store `OMNIPULSE_CHANNELS_JSON` as a JSON object keyed by Supabase workspace ID. Give each workspace only the providers it will use. Use the following provider keys in that workspace’s object:

| Provider key | Server settings |
| --- | --- |
| `x` | `access_token` with user-context write access. Keep the token current. |
| `instagram` | `access_token` for Instagram Login with comment read/write access and `api_version`. Set `managed_media` to an object mapping managed media IDs to their public Instagram URLs. The ingestion worker imports matching public comments. |
| `tiktok` | `access_token` with Organic API comment access and `business_id`. Set `managed_media` to an object mapping owned video IDs to their public TikTok URLs. |
| `youtube` | Google OAuth `client_id`, `client_secret`, and `refresh_token` with `youtube.force-ssl`. Enable `YOUTUBE_COMMENTS_PER_VIDEO` to ingest eligible comments for replies. |
| `whatsapp` | `access_token`, `api_version`, and `phone_number_id`. Add a separate `digest`, `route`, `escalate`, or `crisis` object with `to`, `template`, and `language` for each purpose. Use approved templates with three positional body variables for heading, summary, and link, and use opted-in recipients. |
| `telegram` | `bot_token` and `chat_id` for a chat where an opted-in recipient has started the bot or added it. |
| `sms` | Twilio `account_sid`, `auth_token`, `from`, and `to` for the designated crisis lead. |
| `email` | SendGrid `api_key`, verified `from` address, and complaint destination `to`. |
| `zendesk` | `subdomain`, agent `email`, and `api_token` to create tickets with an internal note. |

If an existing collector already supplies a managed comment, `comment_targets` can map its stored source ID to a `comment_id` and, for TikTok, a `video_id`. Instagram and TikTok public replies require managed media. YouTube uses an eligible comment thread or a top-level comment on a video. Provider scopes and platform restrictions still apply.

Workspace owners opt in to WhatsApp or Telegram briefings in **Settings → Briefing and crisis playbook**. The worker queues one briefing per enabled channel from 07:30 Ghana time when the day’s report exists. Owners can save a holding statement, pause public replies, and notify their configured crisis lead. Editors can publish an approved incident reply or route a complaint. A paused incident cancels queued public replies. An action already handed to a provider can still complete.

### Leads, reply inbox, and red alerts

Apply the Action Center migration on the linked Supabase project before enabling its worker features.

- **Hot Lead Radar** labels recommendation requests, competitor switches, and complaints in the collected watchlist. Editors can review an editable pitch in the radar or triage. Fresh recommendation and switching signals can send one push per workspace per six-hour bucket.
- **Reply Inbox** lists incoming mentions eligible for review and shows the status of approved replies. Use the incident approval screen for posts already attached to an active incident. Instagram and TikTok direct triage publishing supports comments collected from managed media.
- **WhatsApp red alerts** and **SMS red alerts** are opt-in workspace settings. A detected negative spike can send the issue, up to two high-engagement negative excerpts, and a link to the response section of the incident. **Emergency Mode** prepares a holding statement for the usual review flow. Detection follows the ingestion schedule.
- **Send to boss / client** on the fourth briefing card creates a PNG or PDF with the report-day score, top win, and incident resolutions. Mobile opens the share sheet, where WhatsApp is available if installed. Chrome downloads the selected file.
- **7:30 a.m. morning briefing push** is a separate personal opt-in. Enable Firebase and the existing `OMNIPULSE_RITUAL_REMINDERS=1` workflow variable. The worker checks for a fresh unread briefing from 07:30 to 11:00 Ghana time.

For AI trend hooks, set `GEMINI_API_KEY` and `GEMINI_MODEL` as Supabase Edge Function secrets and deploy `supabase functions deploy trend-hooks --no-verify-jwt`. The function forwards the signed-in caller to PostgREST for workspace authorization and rate limiting. If the function or Gemini is unavailable, Street Pulse provides three labeled template hooks.

## Authorized video transcription

Set `OMNIPULSE_MEDIA_URL` to an HTTPS media inventory that can serve creator-owned originals or clips your organization is authorized to process. Set the bearer secret `OMNIPULSE_MEDIA_TOKEN`, a Gemini API key, and `OMNIPULSE_MEDIA_MODEL` or the default Gemini model. Both inventory endpoints accept authenticated JSON POST requests:

- `/candidates` accepts `platform`, `keyword`, `since`, and `limit`. It returns an array of eligible TikTok or YouTube media metadata with `post_id`, `author_handle`, `published_at`, `url`, and optionally `caption`, `likes`, `comments`, `shares`, and `views`. Candidate selection can include videos whose captions lack the keyword.
- `/asset` accepts `platform` and `post_id` and streams an authorized audio or video file with a supported content type. A missing or unauthorized asset returns HTTP 404. The worker reads at most 8 MB per item and analyzes up to `OMNIPULSE_MEDIA_BUDGET` assets per run.

Spoken transcripts and on-screen text can match a watchlist term and appear on the mention. The worker processes authorized inventory assets in memory. Ordinary public caption collection continues independently. [YouTube audiovisual policy](https://developers.google.com/youtube/terms/developer-policies/)

For creator-owned clips, the included `backend/media_inventory.py` implements this contract. Start it with `--manifest /path/to/manifest.json --root /path/to/media` and expose it through an HTTPS reverse proxy. Its manifest is an array of media metadata records like the candidate response, plus `"file"` (relative to the media root), `"authorized": true`, and optional topic `"tags"`. Set the same `OMNIPULSE_MEDIA_TOKEN` on the inventory and worker.

## Run the worker

Python 3.10 or newer is required. The fixture run uses local data and needs no credentials.

```sh
python backend/main.py --dry-run
```

Use the example file to configure a live worker. Copy it to the gitignored `backend/.env` if that file does not exist, then fill in your values using one assignment per line. The worker loads it automatically on Windows, macOS, and Linux. Environment variables supplied by your shell or deployment override local values. [Example environment file](backend/.env.example)

| Integration | Configuration |
| --- | --- |
| Supabase | `SUPABASE_URL` and a server-only `SUPABASE_SECRET_KEY`. |
| YouTube | `YOUTUBE_API_KEY` collects public videos and metrics. Set `YOUTUBE_COMMENTS_PER_VIDEO` to opt in to collection of keyword-matching public comments on those videos. |
| TikTok, Instagram, and X | `APIFY_TOKEN` and a public search actor with an input template for each enabled platform. Instagram's example searches hashtags. |
| Gemini | `GEMINI_API_KEY` and `GEMINI_MODEL` enable contextual Ghanaian Pidgin sentiment, three reply tones, and daily summaries. Without Gemini, the worker uses keyword sentiment and count-based briefings, and the app offers template replies. |
| Firebase | `FIREBASE_SERVICE_ACCOUNT_JSON` or `FIREBASE_USE_ADC=1` enables push delivery. Install `backend/requirements.txt` for this integration. |

The actor templates substitute `"{{keyword}}"` as a search string, `"{{limit}}"` as a number, and `"{{since}}"` as a UTC timestamp. Check the actor's input and dataset output before enabling it. The worker skips private rows and filters actor results to matching public text and handles. It keeps API credentials on the worker.

```sh
python -m pip install -r backend/requirements.txt
python backend/main.py
```

The workflow in `.github/workflows/ingest.yml` runs every four hours and supports manual runs. Add the project URL, actor IDs and templates, and Gemini model as repository variables. Add provider and worker credentials as repository secrets. The daily briefing covers the previous UTC day and refreshes after 06:00 Ghana time when that day’s inputs change. Use `--brief-now` to allow an earlier run. Spikes are evaluated at collection time, so alert latency depends on the worker schedule and provider availability. The default YouTube budget is 15 searches per run.

For a pilot, follow one brand and one competitor, run the worker, and verify the source status and first mentions in the app. A spike should open its incident from a registered phone. The worker records Firebase acceptance and retries per device. Confirm receipt on the phone to test actual delivery.

## Mobile push and web builds

Register the Android and iOS apps in Firebase with their actual package and bundle identifiers. Pass `FIREBASE_PROJECT_ID`, `FIREBASE_SENDER_ID`, and `FIREBASE_ANDROID_APP_ID` / `FIREBASE_ANDROID_API_KEY` or `FIREBASE_IOS_APP_ID` / `FIREBASE_IOS_API_KEY` / `FIREBASE_IOS_BUNDLE_ID` as Flutter defines. On iOS, enable the Push Notifications and Remote Notifications background capabilities in Xcode and upload an APNs key to Firebase. In the signed-in app, enable push in **Settings** and verify receipt on a device.

With the CLI linked to OmniPulse’s Supabase project, apply the latest migration to enable dated incident comparisons and the device-test rate limit. For **Send a test notification**, set the `FIREBASE_SERVICE_ACCOUNT_JSON` Edge Function secret to a service account for the app’s Firebase project, then deploy the `push-test` function. The function uses PostgREST to verify the caller and reserve a test for that caller’s registered installation.

```sh
supabase db push --remote
supabase secrets set --env-file /secure/path/to/push-test.env
supabase functions deploy push-test --no-verify-jwt
```

When Firebase accepts a test, Settings waits for the app to see the message. If the app was in the background, tap the notification to confirm receipt. For password recovery, allow the web app’s base URL and `com.example.ominipulse://auth/callback` in Supabase Auth redirect settings and configure SMTP for email delivery to your users.

```sh
flutter build web --no-web-resources-cdn
flutter build apk --debug
flutter analyze
flutter test
```

For a live web build, add the Supabase defines to `flutter build web` and serve `build/web` over HTTPS. The signed-in report cache belongs to the current account and is cleared on sign-out. The database includes a server-managed subscription tier and references for connecting Paystack or Flutterwave checkout later.

Provider setup references are available in the [Supabase Flutter guide](https://supabase.com/docs/guides/getting-started/quickstarts/flutter), [YouTube search reference](https://developers.google.com/youtube/v3/docs/search/list), [Apify Actor API](https://docs.apify.com/api/v2/actors-runs-post), [Gemini model catalog](https://aistudio.google.com/docs/models), and [Firebase Flutter guide](https://firebase.google.com/docs/cloud-messaging/flutter/get-started).
