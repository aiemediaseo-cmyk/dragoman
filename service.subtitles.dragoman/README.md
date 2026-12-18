# Dragoman (service.subtitles.dragoman) v0.4.1 - test build

Your subtitle interpreter: translates subtitles into your language with Google
Gemini while the video keeps playing. Works on any Kodi 19+ device, for streams
and local files. (Up to v0.1.3 this add-on was called AI Subtitle Translator.)

## Install
1. Settings > System > Add-ons > enable **Unknown sources**.
2. File manager > Add source > `https://aiemediaseo-cmyk.github.io/dragoman/` (name it **dragoman-repo**).
3. Add-ons > Install from zip file > dragoman-repo > `repository.dragoman-1.0.0.zip`.
4. Add-ons > Install from repository > Dragoman Repository > Services > **Dragoman**.
5. Open Add-ons > Program add-ons > **Dragoman**. The first time, it walks you
   through adding your free Gemini API key (create one at
   aistudio.google.com/apikey) and confirming the language.

Installed from the repository, Dragoman is updated by Kodi automatically.
Source code: https://github.com/aiemediaseo-cmyk/dragoman

Coming from AI Subtitle Translator: Dragoman copies your API key, languages to
leave alone and settings on its first start, and offers to switch the old
add-on off (otherwise both would translate every subtitle). Uninstall the old
one afterwards: Add-ons > My add-ons > Services > AI Subtitle Translator.

## Adding your API key
Create the key at aistudio.google.com/apikey. New keys start with `AQ.` and are
about 53 characters long. AI Studio's key list shows them shortened
(`AQ.Ab8R...`): open the key and use **Copy key** to get the whole key. Google
is switching off the old `AIza...` keys; if Dragoman says yours was refused,
create a new one and enter it.

- **Enter Gemini API key...** - the keyboard shows what you type, starts with
  the key that is saved now, and the whole key is shown again before it is
  saved (Save / Edit).
- **Import API key from a web address...** - put the key in a paste on your
  phone or computer and type the paste's address, e.g. `pastebin.com/AbCd1234`.
  Pastebin, paste.kodi.tv, GitHub gists, dpaste, paste.ee, Dropbox and Google
  Drive share links work, and so does any page that shows the key as text.
  Make the paste Unlisted (not Private) and delete it once the key is saved;
  the key then exists only on this device.
- **Import API key from a file...** - a .txt file on a USB stick or network share.

## Using it
Play something, then pick a subtitle (or let a subtitle add-on download one).
If it is not in your language, a small progress bar appears in the corner and
the translated subtitle replaces the original when it is ready (usually well
under a minute for a film). Playback never pauses.

- Subtitles already in your language, or in the languages you choose under
  **Languages to leave alone**, are never translated. Regional variants count
  as the language: Latin American Spanish (`es-419`, "Spanish (LatAm)",
  "Español Latinoamericano") is Spanish, `en-US` is English.
- Subtitles made by add-ons that translate by themselves are left to them.
  Subterra is on that list from the start; change it under **Subtitles from
  other add-ons to ignore...**.
- **Male and female forms:** English rarely shows who is male or female ("I was
  tired"), Bosnian and many other languages must ("bio sam" / "bila sam"). Before
  translating, Dragoman lists the characters (with the cast from Kodi) and works
  out who says each line and to whom, a few hundred lines at a time. Each line
  is then translated with that information, and Dragoman reads the result on
  your device: an "I" or "you" form that contradicts it (Bosnian, Croatian,
  Serbian, Slovenian, Czech, Slovak, Polish, Russian, Ukrainian, French,
  Spanish, Portuguese, Italian) is sent back once to be fixed. It cannot be
  perfect, since subtitles do not always say who is talking.
- **Translate the current subtitle now** (in the menu) translates the last
  subtitle anyway, even if it is in a left-alone language.
- Finished translations are saved, so picking the same subtitle again loads
  instantly without using your Gemini quota.

## Fixing the timing
Subtitles that come too early or too late - or drift further off as the film
goes on - are fixed during playback:

- **Sync assistant:** open **Subtitles > Download > Dragoman** (or the
  Dragoman menu > Sync assistant). Pick a line you have not heard yet from the
  list (the video pauses while you choose) and press OK the moment you hear it.
  Once fixes a delay. If the subtitles drift off again later in the film, run
  it once more there: two lines far apart fix a frame-rate drift too, and a cut
  or an extra scene between them is noticed (the timing is then fixed from
  there on).
- **Frame-rate check:** a subtitle made for a 23.976 fps release played on a
  25 fps video runs about 4 % too slow. Dragoman spots this when the dialogue
  runs on past the end of the video and asks before fixing it (Settings >
  Timing: fix automatically when sure / ask first / off). When it is not sure,
  it only suggests the fix, which is then offered in Subtitles > Download >
  Dragoman.
- Fixes are remembered for that video and subtitle and applied again next
  time, also to translations of it. **Undo the timing fix** (in the subtitle
  dialog or the menu) shows the subtitle as it came, and that is remembered
  too; so is a "no" to the frame-rate question.
- Remote button: map a key to `RunScript(service.subtitles.dragoman,syncassistant)`
  in a keymap to start the Sync assistant directly.
- Applying a remembered or frame-rate fix by itself, Dragoman never switches
  tracks or turns subtitles on: the re-timed copy only replaces the subtitle
  Kodi is showing. Subtitles built into the video file are not touched (use
  Kodi's own subtitle offset for those).

## Settings
- **General:** target language (Auto = Kodi's subtitle language), languages to
  leave alone, add-ons whose subtitles to ignore, which sources to translate (download dialog / automatic
  downloads / files next to the video), translate automatically / ask first /
  do nothing.
- **Gemini:** enter the API key, import it from a web address or a file, test
  it, remove it (the key is kept in the add-on's own `state.json`, so closing
  the settings dialog can never undo it), model (default
  gemini-3.5-flash-lite), switch to another free model when the daily quota
  runs out, and **Work out who speaks to whom first** (on by default; better
  male/female forms for about one extra request per 300 lines - a film takes
  a minute or two longer).
- **Timing:** Sync assistant and Undo (during playback), the frame-rate check
  (fix automatically when sure / ask first / off), and the time taken off each
  press in the Sync assistant (your reaction plus the dialog closing; raise it
  if lines still come a little late after syncing).
- **Advanced:** lines per request, requests per minute, how long to keep saved
  translations, progress bar, notices, detailed log, send log.

## Privacy
Only subtitle text, the title, the plot and the cast names are sent to Google; timings stay on
your device. On Gemini's free tier, Google may use the content to improve its
products. The API key is never written to logs or uploaded reports, and
neither is the address it was imported from (only the site's name).

## Current limits (test build)
SRT and WebVTT subtitles (ASS later). Files are recognised by their content, so
subtitles saved without a .srt ending (a4kSubtitles sometimes does this) work
too. The whole file is translated before it is swapped in. The frame-rate
check only notices subtitles that run too slow (they end after the video); one
that runs too fast is fixed with the Sync assistant.

Log: `special://profile/addon_data/service.subtitles.dragoman/translator.log`,
lines in kodi.log start with `[Dragoman]`.
