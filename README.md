# Introduction

## FFmpeg: The Universal Media Framework

FFmpeg is a complete, cross-platform solution to record, convert, and stream audio and video. It is the engine behind almost every video service you use today, from YouTube to Netflix.

<table data-view="cards"><thead><tr><th align="center"></th><th data-type="content-ref"></th><th data-hidden data-card-cover data-type="image">Cover image</th></tr></thead><tbody><tr><td align="center">I am a User<br>I want to convert, compress, or edit media files using simple commands.</td><td><a href="/broken/pages/Aq1oYXPjxL57FPkZJfnk">Broken link</a></td><td><a href="https://images.unsplash.com/photo-1740252117013-4fb21771e7ca?crop=entropy&#x26;cs=srgb&#x26;fm=jpg&#x26;ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw1fHxsYXltYW58ZW58MHx8fHwxNzc1NDEyNjIxfDA&#x26;ixlib=rb-4.1.0&#x26;q=85">https://images.unsplash.com/photo-1740252117013-4fb21771e7ca?crop=entropy&#x26;cs=srgb&#x26;fm=jpg&#x26;ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw1fHxsYXltYW58ZW58MHx8fHwxNzc1NDEyNjIxfDA&#x26;ixlib=rb-4.1.0&#x26;q=85</a></td></tr><tr><td align="center">I am a Developer<br>I want to build applications using <code>libav*</code> libraries or automated cloud pipelines.</td><td><a href="/broken/pages/RDyPsqvzURdIXqeSjSkB">Broken link</a></td><td><a href="https://images.unsplash.com/photo-1535551951406-a19828b0a76b?crop=entropy&#x26;cs=srgb&#x26;fm=jpg&#x26;ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw4fHxkZXZlbG9wZXIlMjBjYXJ0b29ufGVufDB8fHx8MTc3NTQxMjczNnww&#x26;ixlib=rb-4.1.0&#x26;q=85">https://images.unsplash.com/photo-1535551951406-a19828b0a76b?crop=entropy&#x26;cs=srgb&#x26;fm=jpg&#x26;ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw4fHxkZXZlbG9wZXIlMjBjYXJ0b29ufGVufDB8fHx8MTc3NTQxMjczNnww&#x26;ixlib=rb-4.1.0&#x26;q=85</a></td></tr></tbody></table>

#### The Atomic Pipeline

Understanding FFmpeg requires understanding how data moves through the engine. Unlike simple "converters," FFmpeg treats every file as a stream of packets that must be decoded, processed, and re-encoded.

```mermaid
graph LR
    A[Input File] --> B(Demuxer)
    B --> C(Decoder)
    C --> D{Filtergraph}
    D --> E(Encoder)
    E --> F(Muxer)
    F --> G[Output File]
```

