# director-skill

A Claude Code skill that turns one idea into a short directed film with sound. It plans movement, light, camera and sound first, then builds, checks and renders the film.

## Install

```sh
git clone https://github.com/dshukriddinov1-creator/director-skill ~/.claude/skills/director
```

It needs Node 18 or newer, Chrome or Chromium, and ffmpeg. `node scripts/direct.mjs doctor` says what is there.

`lib/three.js` is three.js r170, under the MIT licence.
