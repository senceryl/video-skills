---
name: video-quality-control
description: Inspect a rendered video or rough cut for technical and creative defects with frame-level tool scans plus native video viewing, report timecoded fixes and verify delivery ("videoyu kontrol et", "ses kayması", "teslim öncesi QC"). Use for actual media review, not prompt writing.
---

# Video quality control

Review the exact candidate in its authorized environment. Recover expected duration, display orientation, delivery specs, required words, intended silence and creative exceptions. For review-only requests leave the source untouched.

Quality bar: every frame is covered either by a deterministic tool scan or by dense model viewing. Native video sampling alone (often ~1 fps) misses single-frame glitches, so it never clears motion, flicker or cut defects by itself.

Context rule: write long per-frame logs to files and bring only summaries and outliers into context. Add `-nostats` to every scan.

## 1. Technical pass

With FFmpeg available, replace INPUT with the quoted media path. Run where the media already resides. Read exit codes and diagnostics.

~~~sh
ffprobe -v error -show_entries format=duration,bit_rate:stream=index,codec_type,codec_name,profile,width,height,sample_aspect_ratio,display_aspect_ratio,pix_fmt,r_frame_rate,avg_frame_rate,color_space,color_transfer,color_primaries,channels,sample_rate,duration:stream_side_data=rotation -of json "INPUT"
ffmpeg -nostdin -nostats -v error -xerror -i "INPUT" -map 0:V -map "0:a?" -f null -
~~~

Require a real video stream and a successful full decode for technical clearance. Compare display dimensions after rotation and pixel aspect correction, codec, duration, frame rate, color metadata and audio tracks against the brief. For variable frame rate use presentation timestamps for sync. Missing narration blocks a narrated cut. Intentional silence can pass without an audio stream.

## 2. Frame-level scans (every frame, zero viewing cost)

~~~sh
# black, frozen and cut points
ffmpeg -nostdin -nostats -hide_banner -i "INPUT" -an -vf "blackdetect=d=0.1,freezedetect=n=-50dB:d=0.25,scdet=t=10,metadata=print:key=lavfi.scd.time:file=cuts.txt" -f null -
# frame-to-frame similarity for flicker, glitches and duplicate frames (index-paired, VFR-safe)
ffmpeg -nostdin -nostats -v error -i "INPUT" -i "INPUT" -filter_complex "[0:v]trim=start_frame=1,settb=1,setpts=N[a];[1:v]settb=1,setpts=N[b];[a][b]ssim=stats_file=ssim.log:shortest=1:repeatlast=0" -fps_mode passthrough -f null -
# real frame timing for holds and stutter (needed for VFR)
ffprobe -v error -select_streams v:0 -show_entries frame=best_effort_timestamp_time,duration_time -of csv=p=0 "INPUT" > frames.csv
# audio, per required track
ffmpeg -nostdin -nostats -hide_banner -i "INPUT" -map 0:a:0 -vn -af "silencedetect=n=-45dB:d=0.5,ebur128=peak=true:framelog=quiet" -f null -
~~~

Two-input filters pair frames by timestamp (framesync), not by frame number. On variable frame rate media a time-shifted copy mispairs frames and creates false duplicates and false glitches, so the scan rewrites timestamps to frame indexes (`setpts=N`) to compare each frame with its true predecessor. Line n in `ssim.log` compares decoded frame n with frame n-1; map it to time through line n of `frames.csv`.

Parse both files with a script and report only outliers: frames whose `All` drops sharply against the local rolling median outside detected cuts (glitch/flicker), frames at ~1.0 inside motion (duplicates/stutter), and frame intervals far above the median interval (holds or dropped frames that VFR encoders store as one long frame instead of duplicates). Compare cuts in `cuts.txt` with the planned timeline; unplanned cuts are leads. Treat all thresholds as leads, verify fades, title holds and pauses in context. Compare integrated loudness and true peak only to applicable delivery targets. If tools are missing, mark those properties untested.

## 3. Native video viewing

**Full pass:** Watch the whole cut with sound at normal speed. Raise the sampling rate as high as the model allows for the cut length (prefer source fps when feasible). Check story flow, pacing, subject and wardrobe consistency, screen direction, cropping, subtitle timing, spelling and readability at target size. Compare speech sync near start, middle and end to separate constant offset from drift. Listen for clicks, clipped words and masked dialogue.

**Dense pass at source frame rate** (clip by start/end offset, or extract full-resolution frames if the model cannot sample that densely):
- every cut ±0.5 s and the first and last 1 s
- every interval flagged in sections 1–2
- every shot with hands, faces, text, logos, prices or fast motion

Inspect hands, faces, morphing, flicker, repeated frames, motion direction and text frame by frame in these intervals. Never downscale dense-pass frames.

## 4. Decision

Report candidate ID, status and coverage: percentage of frames tool-scanned, sampling rate of the full pass and the list of densely viewed intervals. Use BLOCKED for confirmed delivery failures, INCOMPLETE for missing required evidence or unresolved flags, and PASS only after all required checks succeed. List issues by impact with time range, observation, expected result, smallest fix and retest.

    00:08.2–00:09.1 | blocker | price cropped in portrait | move title inside frame | replay portrait export

If repair is requested, recheck changed intervals and neighboring cuts at source frame rate, then repeat sections 1–2 and the full pass on the final encoded file.
