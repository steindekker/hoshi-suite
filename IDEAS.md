# Hoshi Suite Ideas

Tracked roadmap for improvements across `hoshi-reader`, `chimahon`, `hoshi-card`, and `server`.

## 1. Zero-Duplication Shared Data Between Apps *(done)*

Both `nl.steindekker.hoshi` and `nl.steindekker.chimahon` are signed with the same release keystore. Expose Hoshi Reader's setup-managed assets via a `signature`-protected read-only `ContentProvider` (`android:protectionLevel="signature"`) so Chimahon can open them directly via `ParcelFileDescriptor` without copying:

- Offline local word-audio SQLite database (avoids multi-GB duplication)
- `hoshi-card` enrichment pack and sentence pitch model
- Yomitan dictionaries (optional/later)

## 2. Baked-In Fork Defaults & Instant Setup in Chimahon *(done)*

Bring Hoshi Reader's zero-configuration "omakase" first-run experience to Chimahon:

- Ship or auto-fetch a Japanese subtitle font (e.g. Noto Sans CJK JP) and set it as default instead of falling back to Chinese CJK glyphs
- Default preferred subtitle language to `ja`
- Auto-configure the Hoshi Anki note type and `hoshi-card` data (inheriting from Hoshi Reader when installed, or pulling from the setup server otherwise)
- Make installing and configuring the whole suite on a fresh phone nearly instant

## 3. Port Chimahon's Local OCR Photo Lookup into Hoshi Reader *(done)*

Port Chimahon's `chimahon-local-ocr` and camera/gallery flow into Hoshi Reader's Dictionary tab: snap a photo of a physical book, manga, sign, or screen, tap words for instant lookup, and create a 1-tap Hoshi Anki card with the cropped image.

## 4. Auto-Condensed Audio Loop with Jellyfin & Condensed-Audio Server

Add a "Make condensed audio" action (or automatic trigger on episode completion) in Chimahon that notifies the self-hosted condensed-audio pipeline for episodes you watched and mined — turning active anime immersion into passive listening material automatically.

## 5. Unified Cross-Media Immersion Log

Emit lightweight mining and reading/watching events (media title, type, word, sentence, timestamp) across both Hoshi Reader (books + Steam Deck Live) and Chimahon (manga + anime + novels), syncing to a central log or Markdown vault for one unified immersion dashboard.

## 6. Native Compose Dictionary Renderer in Hoshi Reader *(dropped for now)*

Port Chimahon's C++/Compose glossary renderer (`dictionary-renderer-core`) to Hoshi Reader's Dictionary tab (and eventually reader popups) to eliminate WebView cold-start and flicker.

- **Status:** Prototyped and tested on-device, then dropped for now — in practice it felt slower and less refined than Hoshi Reader's existing WebView dictionary renderer.
