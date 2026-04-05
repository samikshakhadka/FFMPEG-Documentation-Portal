# Bitrate & Quality

**Constant Rate Factor (CRF) vs. Presets**

While CRF controls Quality, Presets control Speed.

| **CRF Value** | **Quality Level**       | **Best Use Case**                   |
| ------------- | ----------------------- | ----------------------------------- |
| 0             | Lossless                | Professional Archiving (Huge files) |
| 18            | Visually Lossless       | High-end YouTube uploads            |
| 23            | Default                 | Standard web video                  |
| 28            | Significant Compression | Fast social media sharing           |

**The Encoding Presets**

Use the `-preset` flag to choose how hard the CPU works.

* Options: `ultrafast`, `superfast`, `veryfast`, `faster`, `fast`, `medium`, `slow`, `slower`, `veryslow`.
* The Rule: A "slower" preset results in a smaller file size for the _same_ quality level, but takes significantly longer to finish.
