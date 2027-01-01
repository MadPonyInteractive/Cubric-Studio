> [!IMPORTANT]
> **This is the legacy edition of Cubric Studio: version 2.1.4, from 1 November 2026. It is not maintained.**
>
> **2.1.4 is not what Cubric Studio is today.** Every update since then has gone to the current
> app only: new Flows and models, a new interface, a Windows installer and many fixes. Judging
> Cubric Studio by 2.1.4 is judging an old version. [See what changed](#legacy-214-vs-cubric-studio-today).
>
> - **See the current app:** the [website](https://cubric.studio) shows what it makes, and the
>   [documentation](https://docs.cubric.studio) walks through every Flow with an example.
> - **Buy the current app:** on [Gumroad](https://mad-pony-interactive.gumroad.com/l/ubqygr). One payment,
>   every 2.x update, one licence key for up to 2 computers. Check the
>   [requirements](https://cubric.studio/requirements/) first. [Why it's paid](https://cubric.studio/paid/).
> - **Keep using 2.1.4:** it stays free under AGPL-3.0 on
>   [Releases](https://github.com/MadPonyInteractive/Cubric-Studio/releases/tag/v2.1.4), with no more
>   updates, fixes or support. If something doesn't work in 2.1.4, update to the current version.

> [!NOTE]
> This repository was formerly **Cubric-Vision** (`MadPonyInteractive/Cubric-Vision`). Cubric Vision
> became Cubric Studio at version 2.0. Old links, clones and in-app update checks redirect here
> automatically.

<div align="center">

# Cubric Studio 2.1.4 (legacy edition)

**ComfyUI's engine without the engine room. AI images, video and sound, made easy.**

This repository holds the last free version. The current Cubric Studio lives at [cubric.studio](https://cubric.studio).

[![Latest version](https://img.shields.io/badge/latest-v2.3.3-e84a8a)](CHANGELOG.md)
[![This repo: legacy 2.1.4, not maintained](https://img.shields.io/badge/this%20repo-legacy%202.1.4%2C%20not%20maintained-lightgrey)](#legacy-214-vs-cubric-studio-today)
[![Buy on Gumroad](https://img.shields.io/badge/Gumroad-buy%20Cubric%20Studio-FF90E8?logo=gumroad&logoColor=black)](https://mad-pony-interactive.gumroad.com/l/ubqygr)
[![2.1 code: AGPL-3.0](https://img.shields.io/badge/2.1%20code-AGPL--3.0-blue)](LICENSE)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-555)](https://github.com/MadPonyInteractive/Cubric-Studio/releases/latest)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/WX7tDFSVmY)
[![Roadmap](https://img.shields.io/badge/Roadmap-Trello-0079BF?logo=trello&logoColor=white)](https://trello.com/b/wg1r5aYz/cubric-vision)

[Website](https://cubric.studio) · [Documentation](https://docs.cubric.studio) · [Requirements](https://cubric.studio/requirements/) · [Buy Cubric Studio](https://mad-pony-interactive.gumroad.com/l/ubqygr) · [Why it's paid](https://cubric.studio/paid/) · [Legacy 2.1.4 (free, unmaintained)](https://github.com/MadPonyInteractive/Cubric-Studio/releases/tag/v2.1.4) · [Discord](https://discord.gg/WX7tDFSVmY) · [Roadmap](https://trello.com/b/wg1r5aYz/cubric-vision)

<!-- latest-version -->Latest version: <b>v2.3.3</b> (2026-12-29, on Gumroad) - see what changed in the <a href="CHANGELOG.md">changelog</a>.<!-- /latest-version -->

</div>

---

Cubric Studio is a desktop workspace for making images, video and sound on your
own machine. It runs ComfyUI as its engine, with curated models and tuned
workflows, so there are no node graphs to wire up. Type a prompt, pick a model
and press **Cue**, or ask the built-in agent in plain words. Then refine the
result with masking, editing, upscaling, video and GIF tools. Your prompts,
pictures, videos and project files stay on your disk.

Made by [Mad Pony Interactive](https://madponyinteractive.com). One payment, no
subscription. Local generation costs nothing; cloud models and rented GPUs are
optional and billed to your own account.

## Legacy 2.1.4 vs Cubric Studio today

The current version is listed in the badge above. Everything in this table comes from the
[changelog](CHANGELOG.md), with the version each change arrived in.

| | Legacy 2.1.4 (this repository) | Cubric Studio today |
| --- | --- | --- |
| **Price and licence** | Free, AGPL-3.0 source code | Paid, closed source. One payment, one licence key for up to 2 computers |
| **Updates and fixes** | None since 1 November 2026 | Every 2.x update, with fixes in each one |
| **Flows** | 17 built in | Adds Talking Head, WAN Animate 2, Lip Sync, Keyframes to Video, Video Cut-out, SDR to HDR, Video Detailer, Portrait Detailer, Relight and Angles (2.3.0), and Character Swap (2.3.2) |
| **Video** | The 2.1 video lineup | Adds LTX 2.5 (2.2.0). Extend is a mode in the prompt box on MiniMax H3 and LTX, replacing the Extend Video Flow, and Upscale Video reaches 4K on MiniMax H3 (2.3.0) |
| **Images** | The 2.1 image lineup | Adds P-H3 Image (2.2.4) and P-Image (Cloud) (2.2.15) |
| **Interface** | The 2.1 interface | Prompt in a sidebar with Cosmo, Prompt and Queue tabs; a Directory for models and Flows; prompt and LoRA libraries; folders and search in the gallery (2.3.0). Ctrl+Z takes away a bad generation (2.2.11) |
| **Sound** | Sound generation and audio Flows | Sound cards get their own workspace to trim and set the volume (2.3.0) |
| **Install on Windows** | Portable zip | Signed installer with Start menu shortcuts, and updates that show their progress (2.2.0) |
| **When something breaks** | No support | Error reports go straight to us, privately (2.2.0), and fixes ship in updates |

The screenshots and feature lists below describe **2.1.4**. Much of it carries on in the current
app, but some of it has changed. For the current app, read the
[documentation](https://docs.cubric.studio).

### Before you buy

- **See it working:** the [website](https://cubric.studio) shows finished images and video, and
  each [Flow's documentation page](https://docs.cubric.studio/flows/) shows an example.
- **Check your computer:** [requirements](https://cubric.studio/requirements/) lists the supported
  graphics cards. If your card is on the supported list, your computer meets the requirements
  and Cubric Studio will not run, you get a refund within 14 days. Tell us first and we will try
  to fix it.
- **Ask first:** questions are welcome on [Discord](https://discord.gg/WX7tDFSVmY).

![Cubric Studio 2.1.4 landing page with the five mascots and recent projects](.github/readme/landing.webp)

## What 2.1.4 does

- **Image generation**: a curated lineup of the best open-source image models,
  from fast photographic generators to instruction editors that change only what
  you ask. Each ships with a tuned workflow, so you get strong results without
  parameter fiddling. New models now arrive only in the current version.
- **Video generation**: text-to-video, image-to-video and reference-to-video in
  stages. Preview first, then take the shot further only when it's worth the
  render time. The lineup includes models that generate with sound.
- **Sound and speech**: sound effects, instruments and instrumental music at the
  length you ask for, and text read aloud in a voice you record or pick, in 23
  languages. Dictate a prompt with the mic instead of typing.
- **Flows**: a whole job in one place, from drawing into a photo or building a
  character sheet to extending a video or splitting a song into stems.
  [More below](#flows).
- **An agent inside the app**: ask for what you want in plain words and it
  picks the models, runs the generations and looks at the results.
  [More below](#the-agent).
- **Cloud models on your own key**: Seedream, FLUX.2, Nano Banana, Seedance, Wan
  and Veo through your own DeepInfra key. No download and no GPU, and the prompt
  box shows what a run costs before you press Cue.
- **Remote GPU (optional)**: can't run the heaviest models on your own machine?
  Rent a RunPod GPU on demand and generate on it instead, billed to your own
  account. Everything stays local until you connect.
- **Masking and editing**: brush masks, point masks or auto-detect, inpaint any
  region, place one picture inside another, remove backgrounds and refine
  details. Big photos (up to 16K) import and edit, and SVGs import too.
- **Upscaling**: model-based generative upscalers for images and video, plus
  your own upscaler models.
- **Video tools**: interpolate, resize, crop, upscale (sound and all), trim on
  the clip's waveform, combine and export without leaving the app.
- **GIFs**: make a GIF from selected cards or from a clip, then retime, trim and
  crop it, or cut the subject out of every frame.
- **Projects, gallery and history**: every generation lands in a project with
  full history. Compare results side by side, branch from any earlier version,
  stack and mark cards, and filter the gallery to find anything again.
- **LoRAs and custom models**: point the app at your own LoRA and upscaler
  folders alongside the curated lineup.
- **One-click setup**: the app installs its own ComfyUI engine and downloads
  models for you. After install, no internet needed for local generation.

<table>
  <tr>
    <td><img src=".github/readme/gallery.webp" alt="Project gallery full of generated images"></td>
    <td><img src=".github/readme/history.webp" alt="History workspace with a character sheet and editing tools"></td>
  </tr>
  <tr>
    <td><img src=".github/readme/gifs.webp" alt="GIF workspace with a frame timeline"></td>
    <td><img src=".github/readme/cloud-models.webp" alt="Model picker showing cloud models with their prices"></td>
  </tr>
</table>

## Flows

A Flow is a whole job in one place: it asks for what it needs a step at a time,
installs its own models and hands you a finished result. Open the Flow Library
with the **Flows** button or TAB. Seventeen come with 2.1.4 (the current version has more, [see above](#legacy-214-vs-cubric-studio-today)):

- **Image**: Draw It In, Scribble, Character Sheet, Character Sheet from Images,
  Character Sheet Editor, Outpaint, Make Seamless, Object Stamp and 360 Panorama.
- **Video**: Extend Video, Add Foley, Upscale Video and Video Edit.
- **Audio**: Voice Changer, Stems, Transcribe and Song.

Head Swap and DramaBox are sold separately as Flow packages; drop a package on
the library to install it.

![Flow Library, image Flows](.github/readme/flows-image.webp)

![Flow Library, video and audio Flows](.github/readme/flows-video-audio.webp)

## The agent

Press **Agent** (or A) and ask Cosmo in plain words. It picks and installs
models, runs generations and Flows, and looks at what it made. It asks before
anything costs money. Ask it to save a chain of steps as a routine ("square it,
upscale it, white background") and run that routine on any cards later. The
agent runs on your own DeepInfra, OpenRouter or OpenAI key, or free on Ollama.

![Cosmo, the built-in agent, open beside a gallery of images, video and character sheets, asking before it downloads a model](.github/readme/agent.webp)

### Use it from your AI agent

Claude, Codex and Antigravity can drive Cubric Studio for you: ask for "an image of a red
bicycle in a new project" and it lands in your gallery as a real card, with its prompt and
settings saved. Open **Settings > Connect an agent** and press **Connect** next to your agent.
The connection stays on your computer (`http://127.0.0.1:3000/mcp`), and the app must be open.
Needs Cubric Studio 2.0 or newer.
Manual install steps and what an agent can do:
[cubric-studio-agents](https://github.com/MadPonyInteractive/cubric-studio-agents).

## Video generation

Text-to-video and image-to-video from the latest open-source video models, run
locally, with staged previews so you spend compute only on shots worth
finishing. Some models generate with sound and support first- and last-frame
guidance.


https://github.com/user-attachments/assets/dd4c46e8-6941-49a2-b279-949fa1815aae


## Download and install

**Current version:** buy Cubric Studio on [**Gumroad**](https://mad-pony-interactive.gumroad.com/l/ubqygr)
and download it from there. The [installation guide](https://docs.cubric.studio/installation/)
covers it, including the Windows installer and moving over from a free version.

**Legacy 2.1.4:** the free builds stay on
[GitHub Releases](https://github.com/MadPonyInteractive/Cubric-Studio/releases/tag/v2.1.4), but they are
no longer updated or supported. The steps below are for 2.1.4. There is no installer: extract
and launch. On first run the app sets up its ComfyUI engine and asks where to store models.

**Windows:** extract the zip and run **`CubricStudio.exe`**. Since 2.1.2 every
program in the Windows download is signed by Mad Pony Interactive, so Smart App
Control no longer blocks it. The signature is new, so Windows may still show
*"Windows protected your PC"* for a while: click **More info**, then **Run
anyway**. If an older version did nothing at all when you double-clicked it,
download this one.

**macOS:** downloaded builds are quarantined. Clear it, then launch:

```bash
xattr -dr com.apple.quarantine "<extracted folder>"
```

Then double-click **`start.command`**. Setting up the local engine needs
Apple's Command Line Tools: if setup asks for them, run `xcode-select --install`
in Terminal, let the download finish, then press **Retry**.

**Linux:** extract the tarball and run **`./start.sh`**. Engine setup needs
`git`; the installer will offer to install it if it's missing.

### What you'll need

**Windows 10/11**, **Linux**, or **macOS 14 (Sonoma) or later on Apple Silicon**. Every
Mac with an M-series chip can run macOS 14 or newer.

| Workflow | GPU VRAM | System RAM |
| --- | --- | --- |
| Images | 8 GB+ | 16–32 GB |
| Video and the heaviest image models | 12–16 GB+ | 32–64 GB |

Each model shows its own memory needs in the app, and lighter tiers are
available for smaller machines. If a model is too heavy for your GPU, run it on
a rented remote GPU instead. No suitable GPU at all? Choose **Remote only** at
first launch: the app skips the local engine and generates with cloud models.

## Documentation

The full user guide lives at [docs.cubric.studio](https://docs.cubric.studio):
[getting started](https://docs.cubric.studio/getting-started/),
[projects](https://docs.cubric.studio/projects/),
[prompt box](https://docs.cubric.studio/prompt-box/),
[gallery](https://docs.cubric.studio/gallery/),
[history](https://docs.cubric.studio/history/),
[image tools](https://docs.cubric.studio/image-tools/),
[video tools](https://docs.cubric.studio/video-tools/),
[GIFs](https://docs.cubric.studio/gifs/),
[audio](https://docs.cubric.studio/audio/),
[Flows](https://docs.cubric.studio/flows/),
[the agent](https://docs.cubric.studio/agent/),
[models](https://docs.cubric.studio/models/),
[cloud models](https://docs.cubric.studio/cloud-models/),
[remote GPU](https://docs.cubric.studio/remote/), and
[hotkeys](https://docs.cubric.studio/hotkeys/).

## Help and community

Version 2.1 gets no more fixes. If something doesn't work, update to the paid
version on [Gumroad](https://mad-pony-interactive.gumroad.com/l/ubqygr): every fix lands there.

- [**Discord**](https://discord.gg/WX7tDFSVmY): questions, feedback, feature
  requests and build announcements.

This app started as the first of several planned Cubric apps. They've since
folded into one, which now carries the [Cubric Studio](https://cubric.studio)
name. It was open source up to 2.1.4 and is a paid,
closed-source app from 2.2.

## License

The code in this repository (Cubric Studio up to 2.1.4) is licensed under
[AGPL-3.0-only](LICENSE), and that licence stays in force for it. Cubric Studio
2.2 and later are closed source and sold under their own licence on
[Gumroad](https://mad-pony-interactive.gumroad.com/l/ubqygr).
