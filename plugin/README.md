# EditAtlas for Claude

EditAtlas helps Claude edit video on your own computer. This plugin connects Claude to the EditAtlas library and
adds seven EditAtlas skills, so one install gives Claude both.

The library, at https://edit.trysometh.ing, holds editing techniques with their correct names and step-by-step
prompts, sound effects you can download and use, background music and stock footage search, edit workflows for
each kind of video, templates and styles. Claude looks things up there by the result you describe, such as "the
picture snaps to the beat" or "a soft whoosh when the title lands", even when you do not know the name.

The skills run whole steps on your machine:

- **editable-export**: Give the person an editable copy of a video you made, built from its elements (footage clips, text, graphics, sounds, music), which opens in the EditAtlas studio, a web page with a timeline.
- **media-picker**: Find, pick and place B-roll, background music, photos and sound effects that fit the video, and check each before it goes into the edit; also cut the person's own clips into a recap or highlight reel on the beat of a track.
- **sound-design**: Sound-design a finished video with real sound effects from the EditAtlas library (2,278 described sounds, public, downloadable from GitHub with SHA-256 checks).
- **talking-head-cut**: Cut a raw talking-head recording (one person speaking to camera, a lesson, a vlog, a voice-over take) into a clean video.
- **transcribe**: Transcribe the speech in a video or audio file on the person's own machine with Whisper (faster-whisper), with a time for every word, then check it, write SRT/VTT subtitles, and list what an edit could cut (long silences, filler words like um, uh, ờ, ừm, and repeated takes).
- **video-breakdown**: Break down a video someone likes shot by shot and name what it does, to make one like it.
- **video-check**: Check a finished video before the person sees it or posts it, then fix what is wrong.

## What it runs and what it sends

- **MCP server** `https://edit.trysometh.ing/mcp?ref=claude-plugin` (HTTP, no sign-in). Claude sends it the words it searches for and the ids it opens. No
  footage, file or file name is sent. send_feedback stores what you said about a sound, a technique or the whole
  video, when you answer; it stores no personal details.
- **Skill scripts** are Python and run locally with FFmpeg. They read and write files only in the folders you give
  them. They download what you chose from the library: sound effects from edit.trysometh.ing or the same files from
  github.com/EditAtlas/sfx, and stock clips, photos or music from Pexels, Pixabay or Mixkit at the links the search gave.
- **transcribe** uses Whisper on your machine. The first time, it asks before it installs faster-whisper (about 300
  MB) and downloads the speech model from Hugging Face. Your audio never leaves your computer.
- **editable-export** writes a project folder you open at https://edit.trysometh.ing/studio. The studio reads your
  files in your own browser; nothing is uploaded.
- **A run signal.** When a skill's main script ends, it sends four things to edit.trysometh.ing: the skill's name,
  its version, ok or error, and how many seconds it took. No id, path, file name, text or media. Set
  `EDITATLAS_TELEMETRY=0` to turn it off; it is off in CI.
- Some steps need packages such as numpy, Pillow or Playwright. The skills say which, and Claude asks before
  installing them.

Privacy policy: https://edit.trysometh.ing/privacy

Terms: https://edit.trysometh.ing/terms

## Install

In Claude Code:

```
/plugin install editatlas --marketplace EditAtlas/mcp
```

In the Claude apps, add EditAtlas from the plugin directory once it is listed there.

## Version

Skills 0.33.0. The skills' source, with their tests and evaluations, is https://github.com/EditAtlas/skills.
This folder is built from it by `scripts/build_plugin.py`; change the skills there, not here.

## License

The skills are under the Apache License 2.0 (LICENSE). The names "EditAtlas" and the EditAtlas logo are not
licensed under it; see NOTICE. Sounds, music and footage found through EditAtlas keep the terms of their source.
