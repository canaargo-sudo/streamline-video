# Streamline

Streamline is a lightweight, ad-free video browsing interface powered by the YouTube Data API and YouTube playback.

## Features

- Explore videos across categories and search YouTube
- Continuous loading as you scroll
- YouTube account sign-in, subscriptions, channel pages, playlists, and watch history
- Upload videos to your own YouTube channel, private by default
- Local saved videos and a local watch-history fallback

## Account setup

Google sign-in needs a Google OAuth 2.0 **Web application** client ID. In Google Cloud, enable YouTube Data API v3, configure the OAuth consent screen, and add the deployed site origin as an authorized JavaScript origin. Set the client ID in `index.html` as `OAUTH_CLIENT_ID` before deploying.

The app requests `youtube.readonly` to view account data. Subscribing and unsubscribing requests `youtube`; uploading requests `youtube.upload`. Uploads start as private. Google may require the OAuth app to be verified or the account to be listed as a test user before sign-in is available to everyone.

An API key is only needed for public browsing when signed out. Keep access tokens out of the repository; the app keeps them in memory for the current page session.

## Hosting

This is a static site and can be hosted on GitHub Pages. Playback and search results are provided by YouTube.
