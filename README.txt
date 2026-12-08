SUBHASHREE'S BIRTHDAY WEBSITE
============================

PREVIEW LOCALLY
1. Extract this folder.
2. Open it in VS Code.
3. Install the Live Server extension.
4. Right-click index.html and choose Open with Live Server.

ADD YOUR THREE SONGS
1. Put three MP3 files in assets/music/ and name them:
   song-1.mp3
   song-2.mp3
   song-3.mp3
2. Put your piano background track in assets/music/dreamy-piano.mp3
3. Open index.html and search for: const SONGS = [
4. Edit each song's title, artist, src, start and end values.
   - src is the MP3 path relative to index.html.
   - start and end are seconds into that MP3 (example: 42 to 72 plays 0:42–1:12).
   - Keep end greater than start and within the song's duration.
5. Save and refresh Live Server.

SONG DECK CONTROLS
- Swipe left or use the right arrow to move forward through the three-song loop.
- Swipe right or use the left arrow to go back.
- Tap the active card or Play to play its selected excerpt.
- The background piano fades down/up over half a second when the featured excerpt starts/stops.\n- The vinyl rotates while playing, and its tonearm lowers onto the record.

ADD ALBUM COVERS
1. Put three square images in assets/albums/ named album-1.jpg, album-2.jpg and album-3.jpg.
2. Each cover appears on its matching song card and in the centre label of the spinning vinyl.
3. To use other filenames, edit the `cover` path for each song in the const SONGS array.
4. Square artwork around 800 x 800 pixels is recommended.

ADD PHOTOS
Put image files in assets/photos/ and reference them from index.html using paths such as assets/photos/memory-01.jpg.

PUBLISH
Upload the complete Subhashree-Birthday folder (not only index.html) to Netlify Drop:
https://app.netlify.com/drop

NOTE
The ZIP includes the site, animated doodle GIFs (bunny, music cat, teddy bear), and extra heart-hugging bunny/kitty sticker artwork. It does not include your personal MP3s or photos; add those before publishing. Use music you have permission to share publicly.

MEMORY WHITEBOARD + PERSONAL AUDIO
----------------------------------
Add eight photos:
  assets/photos/polaroid-01.jpg through polaroid-08.jpg

Add eight song files:
  assets/music/memory-01.mp3 through memory-08.mp3

Each Polaroid is paired with one song excerpt. In index.html, search for:
  const memoryTracks = [
Change each start/end value (seconds) to select the exact excerpt.

Add your voice recording:
  assets/audio/voice-message.mp3

The Polaroid images and audio files included in the deployed website folder are public to anyone with the URL. Browser upload previews are temporary and local to the device.

FINAL REVISION NOTES
--------------------
- Journal reader repaired: open cover, previous/next page controls, and a visible Close Journal button. It no longer auto-closes.
- Removed the Ten Little Reasons, mood-note section, last-letter gate, and Our Memory Timeline.
- Three-song stack uses the Previous/Next arrows for directional layered card transitions. The vinyl spins while playing and the tonearm lowers.
- Final Polaroid note flips open. Edit FINAL_NOTE_LINES in index.html (currently six sentences).
- Background piano file: assets/music/dreamy-piano.mp3. Tap Play piano in the header to start it; browsers require a user gesture before audio can play.
- Sound effects are synthesized with Web Audio API and can be switched off using FX on/off.

ASSET CHECKLIST FOR PUBLISHING
------------------------------
Required if you want the related feature to play/show personal media:
- assets/music/dreamy-piano.mp3 (background music)
- assets/music/song-1.mp3, song-2.mp3, song-3.mp3 (three-song vinyl player)
- assets/albums/album-1.jpg, album-2.jpg, album-3.jpg (three album covers)
- assets/music/memory-01.mp3 through memory-08.mp3 (Polaroid soundtracks)
- assets/photos/polaroid-01.jpg through polaroid-08.jpg (Polaroid photographs)
- assets/audio/voice-message.mp3 (your recorded voice message)

All files included in the deployed folder are publicly accessible to visitors with the URL.

LAST-PASS REBUILD
-----------------
- Journal was rebuilt with an explicit open/close state using display toggles. Open the book cover, use Previous / Next pages, and use Close book. It no longer relies on hidden opacity/max-height classes to show the controls.
- Music section has a redesigned stacked playlist layout. The arrows are large and clearly visible; Next and Previous rotate the active card through the stack.
- Added a little surprise button that reveals a rotating compliment with floating hearts.
- All five inline JavaScript blocks passed Node syntax validation. HTML IDs were checked for duplicates and missing getElementById targets.
