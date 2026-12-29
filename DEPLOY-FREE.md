# VYBZ — free web preview deployment

This project is an Expo Router / React Native starter. The current app is a prototype with demo data; it is not yet a production social network.

## What is ready

- Five-tab VYBZ navigation shell
- Neon visual identity and discovery feed
- VYBZ Now demo experience
- Static web export configuration

## What is not ready for a public social-network launch

- Real authentication, accounts, profiles and follows
- Real video upload, storage, transcoding and playback
- Real-time trends and recommendations (current trends are demo data)
- Reporting, blocking, moderation review and appeals
- Age-appropriate onboarding, teen privacy controls and safety workflows
- Privacy policy, terms, account deletion and support processes

Do not enable public uploads, direct messages, or open registration until these systems are implemented and tested.

## Deploy a free web preview with Expo Hosting

1. Create a free Expo account at https://expo.dev/signup.
2. Install Node.js 20 or newer: https://nodejs.org/.
3. In this project folder, install dependencies:

   ```bash
   npm install
   npx expo install @expo/metro-runtime
   ```

4. Check the web build locally:

   ```bash
   npx expo export --platform web
   npx expo serve
   ```

5. Install/use the Expo Application Services CLI and sign in:

   ```bash
   npx eas-cli login
   ```

6. Deploy a preview:

   ```bash
   npx eas-cli deploy
   ```

   Follow the prompts to link the project and choose an available preview subdomain. Expo will print the public preview URL when deployment succeeds.

7. After reviewing the preview, deploy to the production alias:

   ```bash
   npx eas-cli deploy --prod
   ```

Expo Hosting is available on the Expo Free plan, subject to its current quotas and terms. A custom domain is not included in the free tier.

## Important

A successful static website deployment does not turn this prototype into a functioning social network. Treat the first URL as a public product preview only. Keep secrets out of source control; never commit passwords, API keys, signing credentials or private tokens.
