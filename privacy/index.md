# Pocketable for Linkding | Privacy Policy

_Effective: December 30, 2026_

Pocketable for Linkding is an unofficial, local-first client for linkding. It is not affiliated with linkding or Mozilla.

## Data we collect

**None.** Pocketable does not collect, transmit, sell, or share any personal data. There are no analytics, crash-reporting SDKs, ads, accounts, subscriptions, remote configuration, or tracking of any kind.

## Data stored on your device

Bookmarks, tags, bundles, notes, highlights, cached articles, preferences, and widget snapshots are stored on your device (in the app’s private storage and shared App Group container). Your linkding API token and small shared app configuration are stored in the iOS Keychain. To share your server connection with the share extension on sideloaded builds without App Groups, a small server/tag cache may also be stored in the shared Keychain access group.

## Network connections

Pocketable connects only to:

1. The linkding server URL(s) you configure, to sync bookmarks, tags, bundles, notes, highlights, and snapshots.
2. Article pages you open or prefetch in the reader, to extract readable text.
3. `huggingface.co`, only when you explicitly tap **Get** in Settings → Read aloud voice to download an optional Pocket TTS model.

Nothing is sent to the developer or any analytics service. No third-party advertising, tracking, or data-broker services are used.

## Your controls

You can remove a server at any time to delete its token and local data for that server. Clearing the reader cache removes saved article text while keeping bookmarks and highlights. You can delete the app to remove all local data.

## Open-source components

Pocketable uses GRDB.swift (MIT), Mozilla Readability (Apache-2.0), and FluidAudio with optional Core ML packs of Kyutai Pocket TTS (Apache-2.0; model weights CC BY 4.0). Readability runs locally in an isolated web view; only model data — never executable code — can be downloaded.

## Contact

For privacy questions, open an issue at [github.com/say4n/pocketable/issues](https://github.com/say4n/pocketable/issues).
