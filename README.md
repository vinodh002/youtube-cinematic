# Cinematic Studio

Animated flat-vector, comic and cartoon videos in your browser. One click gives you the video, a Short, titles, thumbnails, a description and tags.

**Live site:** https://vinodh002.github.io/youtube-cinematic/

## What it does

- **📜 Topic / History series.** Type any topic ("Hampi Diaries", "World War 2", "Tipu Sultan"). The page reads the Wikipedia article and splits it into parts, so you can make a series one episode at a time without repeating.
- **ಕನ್ನಡ narration.** The whole video in Kannada: the story comes from Kannada Wikipedia and a native Kannada voice reads it.
- **🏢 Business promo.** Short animated promos for 25 kinds of business, in 11 story formats.
- **Free AI voices,** saved into the recording: US/UK English, Indian English, and native Kannada. Indian and Karnataka place names are pronounced properly.
- **Downloads:** MP4/WebM video, 9:16 Short, thumbnails, subtitles (SRT), and copy-ready titles, description and tags.

## How to use

Open the live site, or download `index.html` and open it in Chrome or Edge. It needs internet the first time, to load Wikipedia and the free voice models (about 40–90 MB, downloaded once).

`voice-samples/` holds example recordings of the voices.

## Credits

- Story text: [Wikipedia](https://www.wikipedia.org/) (CC BY-SA 4.0). Each video description names its source article.
- Voices: [Kokoro-82M](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX) via kokoro-js, and [MMS-TTS Kannada](https://huggingface.co/facebook/mms-tts-kan) by Meta, via Transformers.js.
- Fonts: Google Fonts (Poppins, Bangers, Fredoka, Comic Neue, Noto Sans Kannada).
