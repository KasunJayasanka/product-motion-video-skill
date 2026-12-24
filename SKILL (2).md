---
name: class-promo-reel-teaser
description: "Make Facebook/Instagram 9:16 ads for a tuition class from a lesson recording, teacher photo, logo and LMS screenshots: a full-lesson reel that opens with grayscale teaser clips, a short promo reel with an LMS walkthrough, an advice reel, and matching flyers/covers. Use for any class, teacher or institute promo video, teaser, hook intro, reel cover or flyer, including Sinhala ones."
---

# Class promo reel with teaser clips

Works for any teacher, subject, batch, institute or language. Everything in `{braces}` comes from the job's brief. Never carry a name, number, URL, time or colour over from an earlier job.

## 0. Job brief (fill in for every campaign)

```yaml
institute:        {name}            # logo file
teacher:          {name_latin} / {name_local}
qualifications:   [{line1}, {line2}]
course:           {batch} / {subject} / {course_type}   # e.g. exam year, subject, Revision or Theory
mode:             {Online Class | Physical Class | Both}
schedule:         {day(s)} {start_time}
website:          {site_url}
lms:              {lms_url}         # optional; no LMS scene without screenshots
contact:          {whatsapp} / {facebook_name}
copy:             # exact approved lines in the audience's language
  schedule_line:  {..}
  join_before:    {..}              # words shown above the URL
  join_after:     {..}              # words shown beside or below the URL
  past_lessons:   {..}              # optional
teaser_clips:     [{start, end, words_that_must_be_included}]
music:            {none | instrumental}
```

Leave out any element whose field is empty. Do not fill gaps by guessing.

## 1. Collect first, then ask only what is missing
- Lesson video, teacher ORIGINAL photo (not a crop from an old poster), logo file, existing poster.
- Desktop screenshots of the LMS: class list, class page, lesson list with video player.
- The job brief above, including teaser timestamps and the words each clip must contain.
- Ask questions before the first render.

## 2. House rules (defaults; the current request overrides them)
- Non-English copy: only lines the user gave or approved. Never invent one.
- Do not show the fee unless asked. Paint it out of screenshots, along with personal or account data.
- Show the website once per screen. Do not repeat `{site_url}` in a button and again in a sentence.
- No voiceover or music on lesson/advice videos unless asked. Keep the teacher's own voice.
- Short promo may have light instrumental music. No bells, chimes or decorative pops.
- No name label over the bottom-left of the video. Remove the recording's own watermark (`delogo`).
- WhatsApp and Facebook always with icons, in large text.
- No gimmicks and no section headings such as "Problem solving" / "Advice" unless asked.
- Version filenames (`_v2`, `_v3`). Change only what was requested; never drop an earlier element (for example a teaser clip) while editing another.

## 3. Design system
- Canvas 1080×1920.
- Background `linear-gradient(170deg,#132a52,#0b1830 45%,#070f20)`, soft radial blue and orange glows, faint 115° lines.
- Accent: flame `linear-gradient(90deg,#ff3a1a,#ff7a00 50%,#ffc400)`.
- Fonts: Montserrat 800/900, the Noto Sans font for the script (e.g. Sinhala, Tamil) 800 (npm `@fontsource/...`, embed as data URI). Font stack for mixed text lists the local-script font first, then Montserrat, so digits do not fall back to a serif.
- Header: logo in a dark circle (118px) left, glass pill "{batch} {course_type}" right.
- Brand colours: if the institute has its own, replace the navy and flame values everywhere. These are the fallback.
- Video frame: flame border, rounded corners.
- URL: white pill, dark heavy text. Schedule: flame or glass pill.
- Transition: skewed (-14°) flame panel sweeping left to right, ±0.3 s around the cut.

## 4. Full-lesson reel with teaser (main deliverable)

Positions and sizes below suit short titles. Measure long titles or names and shrink or wrap them to stay inside 70px side margins.

### Structure
1. Teaser clip A (grayscale).
2. Flame wipe.
3. Teaser clip B (grayscale).
4. Flame wipe.
5. Full lesson in colour.
6. End card (about 7 s).

Teaser clips are 6 to 8 s each, chosen by the user. One clip or three also works.

### Cutting teaser clips
- A clip must END after the sentence is complete. Do not trust a rough timestamp alone.
- Measure the level every 0.1 s around the requested point and cut at the next real pause:

```bash
ffmpeg -v error -y -ss START -t 4 -i in.mp4 -vn -ac 1 -ar 16000 -f s16le x.raw
python3 -c "
import numpy as np
a=np.fromfile('x.raw',np.int16)/32768.
for i in range(0,len(a),1600): print(i/16000, 20*np.log10(np.sqrt((a[i:i+1600]**2).mean())+1e-9))"
```
- Speech is about -15 to -30 dB; a pause is below -45 dB.
- When the user quotes words at a time ("cut at 6.30 to keep ...words"), they mean the clip should RUN THAT LONG so the words are included. State the final cut time and say the words were not heard.

### Teaser layout (first frame = cover)
- y200 "{batch} {course_type}" flame 900 88px.
- y300 "{subject}" white 90px.
- y408 teacher name, flame 66px.
- Video card x40 y512, 1000×1138, cropped to follow the teacher.
- `filter: grayscale(1) brightness(.78) contrast(1.16)` (a white shirt blows out otherwise).
- Slow zoom 1.00 to 1.06 per clip.
- Schedule in a flame pill over the bottom of the card (y1540).
- Footer bar y1680: website left, WhatsApp right.
- All text fully visible at frame 0, with no entrance animation. Save frame 0 as the cover JPG.

### Lesson layout (keep the whole board or screen)
- Headings: y250 "{batch} {course_type}" 66px, y350 "{subject}", y465 teacher name in the local script.
- Full-width 16:9 video 1040×585 at (20,600) inside a flame border.
- y1230 schedule pill; y1355 `join_before`; y1430 URL pill; y1582 `join_after`; y1665 past-lessons line; y1750 WhatsApp + Facebook bar.

### End card
Logo, teacher name, qualifications, class title, course type in flame, `join_before`, URL pill with shine, `join_after`, pulsing WhatsApp pill, Facebook.

## 5. Advice reel
Same design as the lesson reel, but zoomed on the teacher: card 1040×840 at (20,550), source crop 891×720 that follows him. Bottom block moves down (schedule y1410, URL pill y1566, contacts y1796). Skip the teaser if its clips would repeat within the first half minute.

## 6. Short promo with LMS walkthrough (30 to 50 s, use this one for paid boosting)
100 BPM grid (beat 0.6 s, bar 2.4 s):
1. Hero, 4.8 s: cutout photo; "{batch} {course_type}" LARGE (66px); {subject}; name.
2. Class day, 4.8 s: week strip with the class day(s) lit, big start time.
3. LMS on a laptop, about 8 s: URL types `{lms_url}` → then follow the real path in the screenshots (class → month or unit → recording). Cursor clicks on beats, camera zooms toward each target, then up to four feature chips named after items visible in the screenshots. Take all click coordinates from these screenshots.
4. One continuous class clip (about 24 s): plays inside the LMS player, then grows out of it to 1000×1330, with the teacher's voice.
5. End card, 7.2 s.

Page is one HTML file with a pure `render(t)`, filmed frame by frame with Playwright into ffmpeg.

Music when wanted: `pretty_midi` + `fluidsynth` + FluidR3 (guitar picking, soft piano, bass, light drums, A–E–F#m–D). Duck to 15% under the voice. Effects: soft whoosh on transitions and quiet click taps only.

## 7. Teacher cutout (no white edges)
1. Crop off any banner or watermark at the bottom of the original photo.
2. `rembg` with `isnet-general-use`; keep the largest connected component.
3. Erode the alpha 4px; repaint edge pixels with the nearest interior colour (`scipy.ndimage.distance_transform_edt`).
4. Erode 2px more, darken skin-tone rim pixels slightly, blur the alpha 0.9px.
5. Preview on a solid dark colour and zoom in before using. Fade the bottom with a CSS mask.

## 8. Following the teacher
Per frame, find the columns that separate the teacher from the background. For a light-clothed teacher on a green board, rows 300–592 of a 1280×720 source with `R>110 and R>0.95*G` works. For a whiteboard, dark clothing or slides, do not reuse that test: use `rembg` person masks on sampled frames. Take the weighted centre, smooth with a Hanning window (31–51 frames), clamp the crop. Draw the crop box on 16 sample frames and check it before rendering.

## 9. Flyers and covers
- Two sizes: 1080×1920 (reel cover) and 1080×1350 (post / WhatsApp).
- Order: logo + `{mode}` pill, title, cutout photo, LARGE local-script name (about 108px), SMALL qualifications (about 23px), flame schedule pill, `join_before`, one white pill holding `{site_url}` (66px) + small `join_after` (36px) on ONE line, `past_lessons` on its own line, WhatsApp + Facebook bar.
- Leave clear space (about 25–40px) above and below the join and past-lessons lines. Shrink the photo to make room.
- Offer a short caption using the same approved lines.

## 10. Rendering speed (single CPU, 300 s limit per command)
- Static layouts: screenshot once, overlay with ffmpeg. Cache the still image (`loop=-1:1,setpts=N/25/TB`), do not use `-loop 1` with extra overlay inputs; it is several times slower.
- Render long lessons in blocks of about 150 s, same codec settings (`libx264 -preset superfast -crf 23`, 25 fps), then concat with `-c copy`.
- Following crop in ffmpeg: `sendcmd` file that sets `crop x` per frame.
- When only the teaser changes, re-render the teaser and reuse the lesson blocks and audio.

## 11. Audio
Each voice segment: `loudnorm=I=-14:TP=-1.5`, short fades (in 0.05 s; out only inside the pause), `aformat` 48 kHz stereo, `concat`. Final `alimiter=limit=0.84:level=false`, AAC 160–192k.

## 12. Check and deliver
- Look at a frame strip: first frame, each cut, middle, end card. Check overlaps and line spacing.
- Check duration and size.
- Say plainly that audio was not listened to, give the cut times, and ask the user to play the first seconds.
- Remind them to check that Facebook's buttons do not cover the bottom contacts.
