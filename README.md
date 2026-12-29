# VYBZ — cross-platform social video app starter

A distinctive Expo + React Native + Expo Router starter for iOS, Android and web. Includes a neon editorial design system, vertical swipe-style discovery feed, category discovery, creator entry point, inbox and profile shells.

## Run locally

1. Install Node.js 20 LTS or newer.
2. In this folder run `npm install`.
3. Run `npx expo start`.
4. Press `i` for iOS Simulator, `a` for Android Emulator, or `w` for web. For a physical phone, scan the Expo QR code with Expo Go.

## Current prototype scope

- Functional navigation between five tabs.
- Category filtering and swipe/paging feed presentation.
- Like and save interactions on feed cards.
- **VYBZ Now** signature discovery experience: trend heat list with category filters, rising sound radar, daily challenge participation state, and a live-pulse visual identity. The displayed rankings, counts and sounds are demo data until a backend is connected.
- Responsive React Native layout for mobile and web.
- Sample/demo content only; artwork is typographic/emoji-based and no real video streams are connected.

## What must be built before public launch

This is a front-end starter, not a production social network. Connect a backend (e.g. Supabase or a custom API) for accounts, profiles, follows, comments, likes, uploads, storage, feed ranking, analytics and moderation queues. Implement actual camera/library upload, video transcoding and adaptive streaming (e.g. Mux or Cloudflare Stream), push notifications, reporting/blocking, parental/teen controls, privacy and account deletion. Add content review and safety workflows before enabling public uploads.

### Safety and age-appropriate experiences

The product should use age assurance appropriate to applicable law, teen-default privacy, age-segmented recommendations, restricted direct messaging for minors, limits on discoverability and contact from adults, robust reporting/blocking, human escalation for serious reports, and clear content rules. Do not launch open uploads or DMs until these are implemented and tested. The sample feed contains fictional, non-explicit demo entries.

## Suggested next implementation milestones

1. Supabase Auth + database schema + row-level security.
2. Video upload, transcoding, CDN playback and creator profiles.
3. Connect VYBZ Now to event analytics and a real-time trends API; replace demo trend scores, sound usage and challenge participation with verified backend data.
4. Feed ranking and recommendation controls (including “why am I seeing this?” and reset controls).
5. Moderation pipeline: automated screening + user reports + human review + appeals.
6. Age-aware account setup, teen experience and guardian/legal compliance review.
7. EAS builds, TestFlight, Play internal testing and web deployment.

## Codex handoff prompt

Open this folder in Codex and ask it to continue from `README.md`. Start by auditing the app and implementing a production-grade backend plan before connecting uploads or direct messages. Preserve the VYBZ design system and cross-platform Expo architecture. Do not invent real credentials; use `.env.example` and document every required secret.
