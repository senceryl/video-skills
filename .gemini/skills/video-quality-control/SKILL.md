---
name: video-quality-control
description: Inspect a rendered video or rough cut for technical and creative defects, report timecoded fixes and verify delivery ("videoyu kontrol et", "ses kayması", "teslim öncesi QC"). Use for actual media review, not prompt writing.
---

# Video quality control

Review the exact candidate in its authorized environment. Recover expected duration, display orientation, delivery specs, required words, intended silence and creative exceptions. For review-only requests leave the source untouched.

## Technical pass

With FFmpeg available, replace INPUT with the quoted media path. Read command exit codes and diagnostics. Run locally where the media already resides.

~~~sh
ffprobe -v error -show_format -show_streams -of json "INPUT"
ffmpeg -nostdin -v error -xerror -i "INPUT" -map 0:V -map "0:a?" -f null -
~~~

Require a real video stream and successful full decode for technical clearance. Compare display dimensions after rotation and pixel aspect correction, codec, duration, frame rate, color metadata and audio tracks against the brief. For variable frame rate use presentation timestamps for sync. Missing narration blocks a narrated cut. Intentional silence can pass without an audio stream.

For suspicious intervals use these optional scans. Run the audio scan only on an existing track. Repeat for other required tracks.

~~~sh
ffmpeg -nostdin -hide_banner -i "INPUT" -an -vf "blackdetect=d=0.3,freezedetect=n=-50dB:d=1" -f null -
ffmpeg -nostdin -hide_banner -i "INPUT" -map 0:a:0 -vn -af "silencedetect=n=-45dB:d=0.5,ebur128=peak=true" -f null -
~~~

Treat thresholds as leads. Verify fades, title holds and pauses in context. Compare integrated loudness and true peak only to applicable delivery targets. If tools are missing use available playback or metadata inspection and mark untested properties.

## Editorial pass

Watch at normal speed with sound when intended. Check start, end, each cut and flagged intervals frame by frame. Inspect subject consistency, hands, flicker, motion direction, repeated frames, cropping, subtitle timing, spelling and readability at target size. Compare speech sync near start, middle and end to distinguish constant offset from drift. Listen for clicks, clipped words and masked dialogue.

## Decision

Report candidate ID, coverage and status. Use BLOCKED for confirmed delivery failures, INCOMPLETE for missing required evidence and PASS only after required checks succeed. Sampled frames alone cannot establish motion or audio quality. List issues by impact with time range, observation, expected result, smallest fix and retest.

    00:08.2–00:09.1 | blocker | price cropped in portrait | move title inside frame | replay portrait export

If repair is requested, recheck changed intervals and neighboring cuts, then repeat technical checks and playback on the final encoded file.
