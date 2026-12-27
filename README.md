# Streamline

A fast, single-page YouTube browse, search, and watch app for a laptop. It opens on an Explore feed of popular public videos, so you can start browsing without typing a creator name. It uses no framework, external JavaScript package, analytics, or popup windows. Search thumbnails load lazily, results load a page at a time, and the player is created only after you choose a video.

## Start

Open `index.html` in a current browser. In **Setup**, add a YouTube Data API key, then search. The app keeps the key and saved video list in this browser's local storage. Clearing browser site data removes them.

## Set up search

YouTube's public search API requires an API key. Create a Google Cloud project, enable **YouTube Data API v3**, create an API key, and paste it into Setup. Follow Google's [official authentication guide](https://developers.google.com/youtube/data/guides/authentication). Restrict the key to YouTube Data API v3 and, if you serve the app from a web origin, to that origin.

The Explore feed uses YouTube's public `videos.list` most-popular chart for the US region across categories; Search requests public video search results. The public API does not expose YouTube's personalized Home recommendations, so the Explore feed is not personalized to a Google account. The feed caps videos whose titles or descriptions clearly mention AI-generated content at 20 per feed session. This metadata heuristic cannot reliably identify unlabeled AI videos or distinguish low-effort content. It does not sign into a Google account, access private videos, or download video files. The official YouTube embedded player handles playback and can still display YouTube ads. Streamline removes its own clutter; it cannot make YouTube's player ad-free.

## Notes

- Search uses Google's YouTube Data API and needs an internet connection.
- Search quota is controlled by Google Cloud. A YouTube `search.list` request consumes quota.
- The page loads a feed on startup when a key is saved. Video thumbnails and the player load on demand.
- The feed and search results automatically fetch another page when you scroll near the bottom; there is no load-more button.
- Saved items are stored in this browser on this device.
