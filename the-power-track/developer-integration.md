# Developer Integration

1. Language Wrappers

Most developers do not call the C libraries directly. They use high-level wrappers.

{% tabs %}
{% tab title="Python" %}
Library: `ffmpeg-python`

A high-level, filtergraph-based interface for FFmpeg.

```python
import ffmpeg
(
    ffmpeg
    .input('input.mp4')
    .hflip()
    .output('output.mp4')
    .run()
)
```
{% endtab %}

{% tab title="Node.js" %}
Library: `fluent-ffmpeg`

A popular abstraction for JavaScript and TypeScript.

```javascript
const ffmpeg = require('fluent-ffmpeg');

ffmpeg('input.mp4')
  .videoCodec('libx264')
  .audioCodec('libmp3lame')
  .save('output.mp4');
```
{% endtab %}
{% endtabs %}

2. Webhook Integration

When a job finishes, our system sends a `POST` request to your `callback_url`.

Sample Event Payload:

```json
{
  "event": "transcode.completed",
  "data": {
    "job_id": "ff_v8201",
    "output_url": "https://storage.googleapis.com/bucket/processed.mp4",
    "bitrate": "2500k"
  }
}
```
