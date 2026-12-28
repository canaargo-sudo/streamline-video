# Streamline

Streamline is a lightweight, ad-free video browsing interface powered by the YouTube Data API and YouTube playback.

## Features

- Explore videos across categories and search YouTube
- Continuous loading as you scroll
- YouTube account sign-in, subscriptions, channel pages, playlists, and watch history
- Upload videos to your own YouTube channel, private by default
- Local saved videos and a local watch-history fallback

## Account setup

Google sign-in uses a Google OAuth 2.0 **Web application** client ID configured for the deployed site origin. The client ID is public app configuration; never include the OAuth client secret in this static site.

The app requests `youtube.readonly` to view account data. Subscribing and unsubscribing requests `youtube`; uploading requests `youtube.upload`. Uploads start as private. Google currently lists the app in production, but its YouTube scopes are not verified. Google may show an unverified-app warning and limits unapproved sensitive-scope use to 100 users until verification. Public video browsing and playback do not require sign-in.

Public browsing uses one app-owned YouTube API key that is restricted to this GitHub Pages site and YouTube Data API v3. The key is included in the public client code, so it is not a secret; the restrictions limit where it works. The shared project quota applies to everyone. Visitors do not need to create, paste, or store their own key. Keep OAuth access tokens out of the repository; the app keeps them in memory for the current page session.

## Hosting

This is a static site and can be hosted on GitHub Pages. Playback and search results are provided by YouTube.
