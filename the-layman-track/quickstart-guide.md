# Quickstart Guide

Let's perform your first high-quality video transcode. This command converts a raw video into a web-optimized `.mp4`.

{% stepper %}
{% step %}
### Prepare your file

Place a video file (e.g., `input.mov`) in your current folder.
{% endstep %}

{% step %}
### Run the Transcode

```
ffmpeg -i input.mov -c:v libx264 -crf 23 -c:a aac -movflags +faststart output.mp4
```
{% endstep %}

{% step %}
### Understand the Flags

* `-i` — Input Source: Tells FFmpeg where your file is located.
* `-c:v` — Video Codec: We use `libx264`. It’s the industry standard for web video.
* `-crf` — Constant Rate Factor: This is your "Quality Slider."
  * _Pro Tip:_ Use `18` for high-quality archives and `28` for social media uploads.
* `-c:a` — Audio Codec: `aac` provides high-fidelity sound at low bitrates.
* `-movflags` — Faststart: Essential for web streaming. It allows the video to begin playback instantly.
{% endstep %}
{% endstepper %}

