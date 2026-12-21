# Privacy Policy

**Effective date:** 2026-12-21
**Last updated:** 2026-12-21

This Privacy Policy explains what information dial collects, why, who we share it with, and what you can do about it. We've tried to write it plainly. If something is unclear, email us at [dial@16g.ca](mailto:dial@16g.ca).

## Who we are

dial is operated by **Sixteen Grams**, a corporation registered in Ontario, Canada ("dial", "we", "us"). For privacy purposes, we act as the data controller for the information described below.

## Summary

- We collect the minimum we need to run the app: your account info, what you log (brews, coffees, equipment), and basic device/version info on app launch.
- Most of what you post in dial — brews, ratings, brew notes, usernames — is **visible to other users by default**. Don't put anything in your brews you wouldn't want public.
- We don't sell your data and we don't run advertising. We do use one product-analytics tool (PostHog, hosted in the EU) on the iOS and Android apps to understand how dial is used — details below. The web app doesn't send anything to PostHog. You can opt out at any time by emailing us.
- If you add a coffee by photographing its bag, the photo is sent to Anthropic, whose AI model reads the label for us. We don't keep the photo.
- If you connect an AI assistant such as Claude or ChatGPT to dial (an early access feature), it can read your own dial data, including your private cellar cost and notes, until you disconnect it. It can't change anything.
- When you open a roaster's or coffee's website from dial, we count the visit, tied to your account unless you've opted out of analytics. Roasters only ever see totals, never who visited.
- Your data is stored with Supabase in the United States (Ohio).
- You can delete your account at any time from inside the app.

## Information we collect

### Account information

- **Email address** (for email/password signup, password resets, account communication)
- **Password** (stored hashed by our auth provider; we never see your plaintext password)
- **Apple identifier** (if you sign in with Apple — Apple may also share your name and email; you can hide your real email via Apple's relay service)
- **Username** (chosen by you, public)
- **Full name** (only if Apple shares it on first sign-in; not currently editable in-app)

### Content you create

Anything you log or create in dial, including:

- Brews: ratings, notes, recipes, weights, brew times, TDS/EY measurements
- Coffees, roasters, grinders, brewers, burrs you add
- Photos of coffee bags, if you choose to add a coffee from a photo (see "Bag photos" below)
- Your cellar (what coffees you have, when you got them, when you froze/unfroze them, optional cost and notes — cost and notes stay private)
- Equipment usage records
- App settings and preferences

### Technical information collected on app launch

Each time you open dial, we record:

- IP address
- User agent (device/browser identifier)
- Platform (iOS, Android, web)
- App version (JS bundle, native build, OTA update ID)
- Your user ID (if signed in)

We use this to enforce minimum supported versions, debug issues, and understand basic adoption. Each app launch also writes one session record (the version and device details above, plus your IP and user agent) so we can support debugging and version enforcement. For product analytics, see "Product analytics" below.

### Link visits

When you open a roaster's or coffee's website from dial (on iOS, Android, or the web app), we record:

- Which coffee or roaster it was, where the tap came from (the app, our website, or a shared link), and when
- Your user ID, if you're signed in, unless you've opted out of analytics (see "Product analytics")

Visits through `dial.16g.ca/go/...` links (for example, one someone shared with you) are recorded without any account attached, and we don't count link-preview bots.

We use these counts to show roasters how many people went on to their site, and keep your user ID with a visit for our own analysis of how dial is used. Roasters only ever see totals, never who visited.

### Bag photos

When you add a coffee to the catalogue, you can photograph its bag, or pick a photo of it, instead of typing the details. dial shrinks the photo on your device and sends it through our server to Anthropic, whose Claude model reads the label (the coffee's name, roaster, origin, process, varieties, roast intent, roast date and weight) and fills in the form for you to check before saving.

- **We don't store the photo.** It passes through our server to Anthropic and is discarded once the label is read. Anthropic deletes API inputs within 30 days, unless its automated safety systems flag a request as violating its usage policy, in which case it may keep it for up to 2 years. Anthropic doesn't use API inputs to train its models.
- **Point the camera at the bag.** Anything else in the frame is sent too, so avoid capturing people or personal documents.
- We record that a read happened (when, which model read it, how long it took, whether it worked, and its size in tokens), tied to your account, to limit how many reads one account can make and to track our costs. We don't keep what the label said unless you save the coffee.
- This is optional. You can always type the coffee in instead.

### Connected AI assistants

You can connect an AI assistant, such as Claude or ChatGPT, to your dial account so it can answer questions about your coffee. You start this from the assistant, sign in to dial on our website, and choose whether to allow it. This is an early access feature (see "Purchases and early access features" in our Terms of Service).

- **What it can read:** your own brews (coffees, equipment, grind settings, recipes, measurements, ratings and notes), your cellar (bags, roast and freeze dates, amounts, cost and notes, including the cost and notes that are private from other dial users), your equipment, and your username and settings.
- **Your account details:** to connect, the assistant's provider receives sign-in tokens from dial that carry your email address, your username, how you sign in to dial (email, Apple or Google) and, if you signed up with Apple or Google, the name and profile photo link that account shared with us.
- **What it can't do:** change or delete anything in dial, or read anyone else's private data.
- **Where your data goes:** the assistant reads your data at your request and handles it under its own terms and privacy policy, not ours. It isn't a service provider of ours. The sign-in it uses to reach dial is held by the assistant's provider, not on your device.
- **What we record:** that you allowed the assistant (which assistant and when), and the sign-in session it uses, so we can check every request still has your permission. Like any sign-in, the session notes the network address and software the assistant's servers connect from.
- **Disconnecting:** email [dial@16g.ca](mailto:dial@16g.ca) and we'll revoke the assistant's access; from then on it can't read anything more. Removing dial in the assistant's settings also stops the assistant using it, but we aren't told, so to remove our record of the connection too, ask us. Signing out of the dial app doesn't disconnect it.

## Product analytics

On the **iOS and Android apps only**, we use [PostHog](https://posthog.com) (the `posthog-react-native` library) to understand how dial is used so we can improve it. Events are sent to PostHog's **EU cloud** (`eu.i.posthog.com`), which keeps the event data in the EU. PostHog Inc. is a US company; see "International data transfers" below. The **web app doesn't send anything to PostHog**; like the mobile apps, it does record link visits (see "Link visits" above).

**What we send:**

- Your dial user ID (your account identifier) when you're signed in, so events can be grouped per user.
- Technical context: platform, app version (JS bundle, native build, OTA update ID), and whether you're signed in.
- Product events and their basic properties: screens viewed, brews logged, cellar actions, searches, settings changes, login/signup outcomes, and app open/background with session duration. Properties are limited to things like which item or screen was involved, a rating, and lengths/counts (e.g. how long a note was, how many results a search returned).

**What we do _not_ send to PostHog:** your email, password, username, the text of your brew notes or recipes, or your private cellar cost and notes.

**Legal basis.** For most users we rely on legitimate interest (improving the product). For users in the EU, UK, and Quebec we rely on consent.

**Opting out.** You can opt out of product analytics at any time by emailing [dial@16g.ca](mailto:dial@16g.ca). We'll turn off analytics collection on your account and delete any analytics data we hold about you in PostHog. From then on, link visits you make are counted without your user ID. You can also use the web app, which doesn't send anything to PostHog.

**Retention.** Analytics events are retained according to our PostHog plan's retention period (currently up to 1 year), after which they are deleted.

## How we use your information

- To run the app and let you log and review your coffee
- To read coffee bag labels when you add a coffee from a photo
- To let an AI assistant you connect read your own data
- To authenticate you and keep your account secure
- To enforce minimum supported app versions and deliver over-the-air updates
- To respond to support requests
- To comply with legal obligations (e.g. responding to lawful requests)

We do not use your information for advertising or sell it to third parties.

## What is public to other dial users

By default, dial is a community app. Other signed-in users can see:

- Your username
- Brews you log (including notes and ratings)
- Coffees, roasters, grinders, brewers you've added
- Roast and freeze/unfreeze dates from your cellar entries (cost and notes are kept private)

Entries you add to the shared catalogue (coffees, roasters, and equipment) — and edits you make to existing ones — are attributed to your account in our database and visible to other users and to roaster admins, so people can see who added or last changed an entry.

We do not currently offer a "private brew" or "hide profile" option. Treat anything you post as public.

## Future feature: roaster analytics

We plan to share aggregated and coffee-specific analytics with roasters whose coffees you log — for example, average ratings, brew counts, and brew notes for the coffees they roast. This will be tied to the public brew data described above. We will not share your email, IP address, or private cellar information with roasters. We'll update this policy with more detail before this feature launches.

## Third parties that process your data

dial uses a small number of service providers ("processors") to operate. They process your data on our behalf under their own privacy and security terms:

- **Supabase** — authentication, database, file storage. Hosted in `us-east-2` (Ohio, USA).
- **PostHog** — product analytics on the iOS and Android apps. Event data is stored in PostHog's EU (Frankfurt) cloud; the service is operated by PostHog Inc. (USA). See PostHog's [privacy policy](https://posthog.com/privacy) and [data processing agreement](https://posthog.com/dpa).
- **Apple** — Sign in with Apple, App Store distribution, push notification infrastructure (if/when used).
- **Google** — Google Play distribution (when available).
- **Expo / EAS** — over-the-air updates and app build distribution.
- **Anthropic** — reads coffee bag labels when you add a coffee from a photo. Photos are sent to Anthropic's API (USA) and not stored by dial. See Anthropic's [privacy policy](https://www.anthropic.com/legal/privacy) and [commercial terms](https://www.anthropic.com/legal/commercial-terms).

If we add new processors in a way that materially changes how your data is handled, we'll update this policy.

AI assistants you connect to dial (see "Connected AI assistants") aren't on this list: they read your data because you asked them to, and handle it under their own terms.

## International data transfers

Because our database is hosted in the United States, your data is transferred from Canada (and wherever else you live) to the US for storage and processing. Supabase, our processor, maintains Standard Contractual Clauses and equivalent safeguards for users in the EU, UK, and other regions where required.

Our analytics provider, PostHog, stores event data in its EU (Frankfurt) cloud, but PostHog Inc. is a US company and may access that data from the US under its data processing agreement.

Bag photos you choose to send are processed by Anthropic in the United States.

## How long we keep your data

- **Account and content data** — until you delete your account. When you delete your account, your authentication record, personal data, brews and cellar are deleted; coffees, roasters, and equipment you added to the shared catalogue are kept (your name is dissociated from them).
- **Session telemetry** (IP, user agent, version) — retained to support debugging and version enforcement, and deleted when you delete your account. Records from launches while signed out are retained indefinitely for now. We may shorten this in the future and will update this policy if we do.
- **Link visits** — kept with no set end date for now, as part of the counts roasters see. When you delete your account, your user ID is removed from them.
- **Bag photo reads** — the record of each read (time, model, outcome, duration and token counts, not the photo or the label's text) is kept with your account and deleted with it.
- **Connected assistants** — the record that you allowed an assistant, and its session, are kept until we revoke the connection at your request or you delete your account.

## Your rights

You can:

- **Access, correct, or delete your data.** Delete your account in-app under Profile → Delete Account. To access or correct other data, email us.
- **Export your data.** In the app, go to Profile → Export data for a machine-readable copy. If you can't, email [dial@16g.ca](mailto:dial@16g.ca) and we'll send you one within **30 days**.
- **Opt out of product analytics.** Email [dial@16g.ca](mailto:dial@16g.ca) and we'll turn off analytics on your account and delete any analytics data we hold about you in PostHog. Link visits you make from then on aren't tied to your account. (The web app doesn't send anything to PostHog.)
- **Withdraw consent** to processing where consent is the legal basis. The simplest way to do this is to delete your account.
- **Complain to a regulator.** In Canada, the Office of the Privacy Commissioner of Canada (priv.gc.ca). In the EU/UK, your local supervisory authority. In California, the California Privacy Protection Agency.

We don't charge for these requests. We may ask you to verify your identity before acting on one.

## Security

- All traffic between your device and our servers is encrypted with TLS.
- Supabase encrypts data at rest.
- On mobile, your auth tokens are stored in the device's secure storage (iOS Keychain / Android Keystore via Expo SecureStore).
- On the web app, your session is stored in the browser's `localStorage`, which is not encrypted and is accessible to scripts running in the page; this is standard for web sessions but carries the usual browser security risks.
- When you sign in on our website to connect an AI assistant, that session is kept in a secure cookie that scripts on the page can't read, and only the connection page receives it.
- A connected AI assistant gets read-only access that's checked on every request, and ends as soon as the connection is revoked.
- No security is perfect. If we ever experience a breach that affects your data, we'll notify you and the relevant regulators as required by law.

## Children

dial is not intended for users under 16. We do not knowingly collect personal information from anyone under 16. If you believe a child under 16 has created an account, email us and we'll delete it.

## Marketing communications

We do not currently send marketing or promotional emails. We only send transactional emails (e.g. password reset, account-related notices). If we ever start sending marketing emails, you'll be asked to opt in first.

## Changes to this policy

When we make material changes, we'll update the "Effective date" at the top and surface the change in the app on your next launch. Continuing to use dial after a change means you accept the updated policy.

## Contact

Questions, requests, or complaints: [dial@16g.ca](mailto:dial@16g.ca).
