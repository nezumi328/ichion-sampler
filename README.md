# Ichion Sampler 一音

One sound from you. A whole instrument.

Record any sound with your microphone, or load an audio file, and play it on a keyboard. *Ichion* (一音) means "one sound" in Japanese.

## Features

- Pitch detection with automatic root key
- Optional tuning to equal temperament, with a further option to flatten pitch wobble (A4 = 440–443 Hz)
- Formants that follow the pitch or stay fixed
- Playable from the computer keyboard, a MIDI keyboard or the on-screen keys
- Automatic start and end points based on loudness
- Forward, forward–reverse and reverse loops with draggable loop points and crossfade
- Playback speed from 25% to 200% without changing the pitch
- Resonant low-pass filter with envelope, a wobble that reaches audio-rate FM, and heavy drive
- Hold and one-shot playback, plus reverse
- Glide (portamento) between notes, and a mono mode
- Microphone selection with an input level meter
- The last five recorded or opened sounds are kept automatically in the browser, with one-tap return to the previous sound
- WAV export with root key and loop points
- Save sounds with their settings in the browser, or as a WAV file that restores them when opened
- Record a performance, or open a MIDI or MusicXML file, play it with the current sound and export it as a WAV file

Everything runs in the browser. Recordings and files are not sent anywhere.

## Use

Open `index.html` in Chrome or Edge. Safari does not support MIDI keyboards. The interface is available in English and Japanese; add `?lang=en` or `?lang=ja` to the address to choose one.

There is no build step: the app is a single HTML file.

---

録った一音を、そのまま鍵盤で弾けるサンプラーです。ChromeかEdgeで `index.html` を開いて使います。音の処理はすべてブラウザ内で行い、外部には送信しません。
