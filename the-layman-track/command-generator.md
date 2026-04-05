# Command Generator

<details>

<summary>How to convert MP4 to WebM (For Web)</summary>

WebM is highly efficient for modern browsers.

```
ffmpeg -i input.mp4 -c:v libvpx-vp9 -crf 30 -b:v 0 -b:a 128k -c:a libopus output.webm
```

> Why this works: VP9 is a superior codec to H.264 for web delivery. Using `-b:v 0` tells the encoder to focus purely on the Quality (`-crf`) rather than a fixed bitrate.

</details>

<details>

<summary>How to extract Audio (MP3) from Video</summary>

Sometimes you only need the sound.

```
ffmpeg -i video.mp4 -vn -ar 44100 -ac 2 -b:a 192k audio.mp3
```

> Why this works: The `-vn` flag stands for "Video Null"—it tells FFmpeg to discard the video stream entirely, making the process lightning fast.

</details>

<details>

<summary>How to resize for Instagram/TikTok (9:16)</summary>

Vertical video is the standard for social media. This command scales and crops to 1080x1920.

```
ffmpeg -i horizontal.mp4 -vf "scale=ih*9/16:ih,scale=1080:1920" output_vertical.mp4
```

> Why this works: We use a "Filtergraph" (`-vf`) to calculate the aspect ratio relative to the input's height (`ih`), ensuring the crop doesn't look stretched.

</details>

