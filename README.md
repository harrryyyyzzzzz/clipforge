# ▶ Clipforge

A video editor and video generator that runs entirely in your browser. It's one HTML file, with no install, no account and no uploads. Your videos never leave your computer.

**[Open Clipforge →](https://harrryyyyzzzzz.github.io/clipforge/)**

## ✨ Generate a video
- **Text → Video:** write one line per scene. Clipforge designs each scene with an animated background, animated text, transitions and music. It comes with 18 templates, including trending formats (Year recap, Loading 0→100%, Before/After, Top 5, POV, Holiday), story formats (Myth / fable, Explainer, Collage story, Neon hype, Sale poster) plus Birthday, Travel, Motivation, Product promo, Channel intro, Fun facts and Love note, and 17 visual styles, including Storybook myth, Whiteboard doodles, Chalkboard, Neon outline, Paper collage and Bold type poster. Add a **🎙 voice** and it reads your script aloud (8 narrators, calm / natural / energetic delivery, “…” for dramatic pauses): each scene is timed to the voice and each word lights up as it's spoken. Or make only the voice, one clip per line, and edit the rest yourself. The voice runs on your computer after a one-time 90 MB download.
- **Auto-edit my clips:** turns your photos and videos into a montage. It picks highlights, cuts on the beat of the music, and adds camera motion, a color look, transitions and titles.
- **📚 Audiobook story:** browse free, public-domain audiobooks from [LibriVox](https://librivox.org), read by real volunteers. There are shelves for Myths and Legends Around the World (18 collections), Greek & Roman, Norse, Celtic, Japan, China, India (Jataka, Panchatantra, Ramayana, Mahabharata), Egypt, Africa, Native American, Hawaii, fairy tales, Theology & faith (Augustine, Chesterton, Spurgeon, The Imitation of Christ…) and Sacred texts, plus search. Listen first, pick how much to use (a 50-second reel up to the whole tale) and whether to start at the beginning or at the strongest passage, and Clipforge makes a painted storybook video: it leaves out the LibriVox notices and reader announcements, changes the scene every few seconds, and writes each line on the page exactly as it's read.
- **Long video → shorts:** give it a podcast, interview, class or livestream. Clipforge writes down every word (speech recognition runs on your computer, nothing is uploaded), scores 20–75 second moments that work on their own (a hook in the first seconds, a clear payoff, a twist, a real example) and flags risks like "may need earlier context". Pick one and it becomes a 9:16 short with the long pauses and "um"s cut, a hook title and captions timed to each spoken word. The first run downloads a speech model once (150 MB for English, 290 MB for any language).
- **Music:** creates an original, royalty-free soundtrack (Upbeat, Chill, Epic or Ambient) at any length.
- **Sound effects, added for you:** whooshes on transitions, a slam on the opening hook, and accents that fit each template (a camera shutter for each month of a year recap, a drum roll before #1, and so on).

## 🎬 Edit
- Timeline with video, overlay and audio tracks (extra rows appear automatically)
- Trim by dragging edges, split (`S`), duplicate, delete, undo/redo, snapping
- 13 transitions: whip pan, zoom punch, crossfade, dip to black, flash, slide, wipe, circle, zoom, blur, glitch…
- 9 looks (Cinematic, Vintage, Noir, Vivid, Dreamy…) plus manual color, vignette, grain and cinematic bars
- Camera motion (zoom, pan, punch zoom, camera shake), crop, reframe (including whole frame on a blurred background), mirror, speed 0.25×–4×, volume, fades
- Text with 9 style presets (including Hook, Captions and Tiny text) and 16 animations, including TikTok-style captions that highlight each word, a slam-in hook, quick snap and neon flicker
- Bold condensed fonts (Anton, Bebas Neue), a storybook serif (Cormorant Garamond) and a handwritten font (Caveat)
- Emoji stickers, picture-in-picture, split screen, and 11 animated backgrounds (storybook night, whiteboard doodles, neon frames, paper collage, bold poster and more)
- Drag text and stickers directly on the preview
- 35 built-in sound effects (whooshes, hits, risers, pops, dings, reactions), free to use with no credit needed. See [sfx/CREDITS.md](sfx/CREDITS.md)
- Search thousands more free sound effects from [Openverse](https://openverse.org). Clipforge shows the credit line when a sound needs one
- Record your camera, screen or a voiceover
- Autosaves in your browser

## ⬇ Export
MP4 (or WebM in browsers without MP4 recording) in 16:9 (720p, 1080p, 4K), 9:16 for Reels/TikTok/Shorts, 1:1 or 4:5, at 24, 30 or 60 fps.

## Use it
Open the link above, or download `index.html` and double-click it. Works best in Chrome or Edge.

1. Pick a size (Reel, YouTube, Square or Post) and how to start: **from text**, **from your clips**, or **edit it yourself**.
2. Use the tool bar (Media, Text, Stickers, Backdrops, Music) to add things. Click anything on the timeline to change it. Extra settings are under **More options**.
3. Press **Export**.

It works on phones too: the tools move to a bottom bar and the panels slide up.

## Good to know
- Export plays the video through in real time. Keep the tab open and visible while it runs.
- Projects are saved in the browser you used. Clearing your browser data removes them.
- Some color effects may not work in older versions of Safari.
- Built-in sound effects and sound search need the website version (they don't load when you open the downloaded file directly).
- Long video → shorts works best with recordings up to about an hour. The English model is fast; the any-language one is slower.

## Credits
The storybook, whiteboard, neon, collage and poster styles and the shortlist-first shorts workflow follow the published notes in [OpenMotion](https://github.com/nexu-io/openmotion) (Apache-2.0); all Clipforge code is written from scratch and no OpenMotion code or media is included. Audiobook narration comes from [LibriVox](https://librivox.org) volunteers (public domain) via the [Internet Archive](https://archive.org). Voices use [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0) through [kokoro-js](https://www.npmjs.com/package/kokoro-js). Speech recognition uses [Whisper](https://github.com/openai/whisper) through [Transformers.js](https://github.com/huggingface/transformers.js).

## License
MIT. See [LICENSE](LICENSE).
