<p align="center">
  <img src="public/favicon.svg" alt="yt-redirect logo" width="160" height="160">
</p>

<h1 align="center">yt-redirect</h1>

<p align="center">
  <strong>Turn a YouTube link into a full-window, looping video</strong>
</p>

<p align="center">
  <a href="https://github.com/edbfi/yt-redirect/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/yt-redirect/ci.yml?branch=main&amp;event=push&amp;label=CI&amp;style=flat" alt="CI"></a>
  <a href="https://github.com/oven-sh/bun" title="Bun source"><img src="https://img.shields.io/badge/Bun-000000?style=flat&amp;logo=bun&amp;logoColor=white" alt="Bun"></a>
  <a href="https://github.com/microsoft/TypeScript" title="TypeScript source"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&amp;logo=typescript&amp;logoColor=white" alt="TypeScript"></a>
  <a href="https://github.com/withastro/astro" title="Astro source"><img src="https://img.shields.io/badge/Astro-BC52EE?style=flat&amp;logo=astro&amp;logoColor=white" alt="Astro"></a>
  <a href="https://github.com/sveltejs/svelte" title="Svelte source"><img src="https://img.shields.io/badge/Svelte-FF3E00?style=flat&amp;logo=svelte&amp;logoColor=white" alt="Svelte"></a>
  <br>
  <a href="https://github.com/edbfi/yt-redirect/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--or--later-blue?style=flat" alt="License: AGPL-3.0-or-later"></a>
</p>

Paste a YouTube link at [yt.edb.fi](https://yt.edb.fi) and it opens through yout-ube.com, a separate site, in YouTube's own player without the rest of the page.

<p align="center">
  <img src="images/preview.gif" alt="A YouTube link is pasted into yt-redirect. After Convert and Open is selected, the video Big Buck Bunny plays across the whole window." width="720">
</p>

## Use it

1. Open [yt.edb.fi](https://yt.edb.fi). It starts in Danish; choose English at the top right.
2. Paste a link to a video, Short or live stream, from YouTube or YouTube Music.
3. Select **Convert and Open**.

A start time in seconds (`t=90`) or a public playlist is kept when the link also points to a video.

The link is converted in your browser. Opening the result sends the video ID, and any start time or playlist, to yout-ube.com, which uses Google Analytics, and then to YouTube.

## Run it locally

You need [Bun](https://bun.sh).

```sh
git clone https://github.com/edbfi/yt-redirect
cd yt-redirect
bun install
bun run dev
```

Then open <http://localhost:4321>. [Development](docs/development.md) covers builds, tests and adding a language.

## License

[AGPL-3.0-or-later](LICENSE). Third-party components keep their own licenses. The preview shows [Big Buck Bunny](https://peach.blender.org), © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
