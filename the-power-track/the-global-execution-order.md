# The Global Execution Order

FFmpeg reads commands from left to right. Understanding the "Position" of a flag is the #1 mistake users make.

The Template: `ffmpeg [global_options] {[input_options] -i input} {[output_options] output}`

1. Global Options: Affect the whole session (e.g., `-y` to overwrite files).
2. Input Options: Must come _before_ `-i`. They tell FFmpeg how to read the file.
3. Output Options: Must come _after_ the input. They tell FFmpeg how to encode the result.
