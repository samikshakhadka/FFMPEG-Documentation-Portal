# Installation Guide

FFmpeg is a command-line tool. It does not have a "double-click" installer; it must be available in your system's `PATH`.

{% tabs %}
{% tab title="Linux" %}
The official repository provides a stable build.

```
sudo apt update
sudo apt install ffmpeg
```
{% endtab %}

{% tab title="macOS" %}
We recommend using Homebrew. It automatically handles dependencies like `x264` and `lamemp3`.

```
brew install ffmpeg
```
{% endtab %}

{% tab title="Windows" %}


1. Download the "GPL Shared" build from [Gyan.dev](https://www.gyan.dev/ffmpeg/builds/).
2. Extract the folder to `C:\ffmpeg`.
3. Important: Add `C:\ffmpeg\bin` to your System Environment Variables (Path).&#x20;

_<mark style="color:$warning;">Windows Users: If you type ffmpeg in the command prompt and get "command not found," you have skipped the Environment Variables step. You must restart your terminal after updating the Path.</mark>_
{% endtab %}
{% endtabs %}

