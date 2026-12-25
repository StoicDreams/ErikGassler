<webui-data data-page-title="Projects" data-page-subtitle="Things I've made, and where to try them"></webui-data>
<webui-data data-page-description="Screenshots and clips of software I build: the game Faryn, Task Proxy, Task Story, Blue Cherub, Vocal Bin, Ap Tul, and the Web UI framework."></webui-data>
<webui-data data-page-next-page='{"name":"Notes","href":"/notes"}'></webui-data>

<webui-page-segment elevation="10">

I build and run my own projects through my companies, Stoic Dreams and Wyrdloom Studios. Most of my projects have a site you can open and try right now.

The website and app screenshots and clips below load straight from each project's live site. Each site captures its own screenshots from its real interface when it releases, so you're seeing the project as it is today.

</webui-page-segment>

## Faryn

<webui-feature>
<webui-youtube slot="media" video="NhVo5bzAjYU" label="Faryn early gameplay demo video"></webui-youtube>

An action-adventure inspired by the 8-bit and 16-bit classics. It's the first game from my studio, Wyrdloom Studios. It's very early in development, and I'm still testing ideas for how it looks and plays, and overhauling its engine toward more realistic visuals and animations, but you can try the free demo on Steam.

**Rust, on my own engine**

<webui-flex gap="2" wrap>
    <webui-link href="https://store.steampowered.com/app/4514940/Faryn/" target="_blank" icon="steam">Play the free demo</webui-link>
    <webui-link href="/blogs/faryn-demo-on-steam" icon="gamepad">About the demo</webui-link>
    <webui-link href="https://www.farynthegame.com" target="_blank" icon="globe">farynthegame.com</webui-link>
</webui-flex>
</webui-feature>

<webui-cards card-width="300">
    <webui-card name="Explore" avatar="compass">
        <img src="https://www.farynthegame.com/img/faryn/shrine.webp" alt="Faryn by the shore, near the first buildings">

        Wake on a quiet beach and find out where you are.
    </webui-card>
    <webui-card name="Fight" avatar="sword">
        <img src="https://www.farynthegame.com/img/faryn/forest-goblin.webp" alt="Faryn meets a goblin among the trees">

        Aim the sword yourself. One clean hit ends a fight.
    </webui-card>
    <webui-card name="Piece it together" avatar="book-open">
        <img src="https://www.farynthegame.com/img/faryn/manual-map.webp" alt="The instruction booklet's world map and how to play">

        The manual's pages are scattered around the world.
    </webui-card>
</webui-cards>

### How I'm making it

<webui-page-segment elevation="10">

I make Faryn with two tools I'm building alongside the game. **Fabric Engine** draws the world, working out every shape and its light with math instead of 3D meshes. **Fabric Creator** is the editor where I paint the maps and build the models. Both tools are for my own use, and both change as the game does. If you're curious, read [how the engine drew Faryn's world before its current overhaul](/blogs/fabric-engine-shapes-without-meshes).

</webui-page-segment>

<webui-cards card-width="300">
    <webui-card name="Painting the world" avatar="paintbrush">
        <img src="https://www.wyrdloom.com/img/fabric/creator-map-render.webp" alt="Fabric Creator's Map view, painting the world's tile map">

        Maps are painted tile by tile, in the same look the game has.
    </webui-card>
    <webui-card name="Building a goblin" avatar="cube">
        <img src="https://www.wyrdloom.com/img/fabric/creator-goblin-render.webp" alt="Fabric Creator's Model view, showing the goblin model">

        Every creature is put together from simple shapes.
    </webui-card>
    <webui-card name="The toolbox" avatar="wrench">
        <img src="https://www.wyrdloom.com/img/fabric/creator-game-tools.webp" alt="Fabric Creator's toolbox, with game, project, tile map, model, and studio tools side by side">

        The editor's tools sit in their own window, beside the game.
    </webui-card>
</webui-cards>

## Task Proxy

<webui-feature src="https://www.taskproxy.com/video/loops/git-commit-ready.webp" video="https://www.taskproxy.com/video/loops/git-commit-ready.mp4" alt="The Task Proxy Git Controller, showing changed files, a commit message, and a side-by-side diff" reverse>

A lightweight, cross-platform desktop tool for project documentation, scripts, and automations, for Windows, Mac, and Linux. It keeps pages and settings in the repository so teams share them through git, runs parameterized scripts with generated inputs, and stores secrets in the operating system's credential manager. Its Git Controller reviews, commits, and syncs changes from the same window.

**Rust**

<webui-flex gap="2" wrap>
    <webui-link href="https://www.taskproxy.com" target="_blank" icon="globe">taskproxy.com</webui-link>
    <webui-link href="https://github.com/StoicDreams/TaskProxyApp" target="_blank" icon="github">Source on GitHub</webui-link>
</webui-flex>
</webui-feature>

<webui-cards card-width="300">
    <webui-card name="Processes" avatar="list">
        <webui-loop-video src="https://www.taskproxy.com/video/loops/processes.mp4" poster="https://www.taskproxy.com/video/loops/processes.webp" alt="Processes' Orphaned preset finding a Storybook server left running, with its details and Stop buttons"></webui-loop-video>

        Finds dev servers and tools left running, and stops them.
    </webui-card>
    <webui-card name="Team pages" avatar="users">
        <webui-loop-video src="https://www.taskproxy.com/video/loops/page-onboarding.mp4" poster="https://www.taskproxy.com/video/loops/page-onboarding.webp" alt="An onboarding page in Task Proxy, with steps and a run button on each script"></webui-loop-video>

        Onboarding guides and runbooks with a run button on every step.
    </webui-card>
    <webui-card name="Jira plugin" avatar="puzzle-piece">
        <webui-loop-video src="https://www.taskproxy.com/video/loops/jira/views.mp4" poster="https://www.taskproxy.com/video/loops/jira/views.webp" alt="The Jira plugin's Views page, listing the built-in View and a project View"></webui-loop-video>

        Plugins add features such as Jira issue tracking.
    </webui-card>
</webui-cards>

## Blue Cherub

<webui-feature src="https://www.bluecherub.com/img/screenshots/studio/animate-timeline.png" video="https://www.bluecherub.com/img/screenshots/studio/animate-timeline.mp4" alt="The Blue Cherub studio's Animate tab, with a timeline of keys for each part below the drawing">

A free animation studio in the browser. Rig any SVG drawing by giving its parts pivots and parents, then pose it and animate it on a keyframe timeline. Scenes are evaluated in Rust compiled to WebAssembly, and exported as MP4 video, encoded in the browser with WebCodecs, or as PNG frames.

**JavaScript, Rust, WebAssembly, SVG, WebCodecs**

<webui-link href="https://www.bluecherub.com" target="_blank" icon="globe">bluecherub.com</webui-link>
</webui-feature>

## Vocal Bin

<webui-feature src="https://www.vocalbin.com/img/screenshots/pages/text-to-speech.png" href="https://www.vocalbin.com" alt="Vocal Bin's Text to Speech tool, with sliders for pitch, speed, intonation, and voice quality" reverse>

Vocal Bin is a project I'm doing just for fun, because I like experimenting with this kind of technology. It's a speech synthesizer I'm writing from scratch, with no recordings and no AI.

Type English and hear it read aloud, shape the voice with sliders, and save WAV files. It is a classic formant synthesizer, a voice source feeding filters that shape each sound, written in Rust and run in the browser as WebAssembly in an AudioWorklet.

**Rust, WebAssembly, Web Audio**

<webui-link href="https://www.vocalbin.com" target="_blank" icon="globe">vocalbin.com</webui-link>
</webui-feature>

## Task Story

<webui-feature src="https://www.taskstory.com/img/screenshots/dashboard.png" href="https://www.taskstory.com" alt="The Task Story dashboard, with a team's tasks, solutions, and problems side by side">

Project management for software teams that ship in short, continuous iterations. Teams define the problem first, try more than one solution, and track the tasks behind each one, the workflow from my book, [CASE](/blogs/book_published_for_case_continuous_agile_software_engineering).

Its guides are useful with any tracker, such as [how to record the solutions you rejected](https://www.taskstory.com/guides/record-rejected-solutions).

**JavaScript, Web UI**

<webui-link href="https://www.taskstory.com" target="_blank" icon="globe">taskstory.com</webui-link>
</webui-feature>

## Ap Tul

<webui-feature src="https://www.aptul.com/img/screenshots/pages/image-converter.png" href="https://www.aptul.com" alt="Ap Tul's Image Converter, with resize, format, and quality options" reverse>

A library of over 30 privacy-focused browser tools: image conversion and resizing, PDF merging and splitting, a JWT decoder, a regex tester, and more. Files are processed on the device, much of it in Rust compiled to WebAssembly, rather than uploaded to a server.

**JavaScript, Rust, WebAssembly**

<webui-link href="https://www.aptul.com" target="_blank" icon="globe">aptul.com</webui-link>
</webui-feature>

## The platform behind them

<webui-cards card-width="340">
    <webui-card name="Web UI" avatar="puzzle-piece" theme="primary" link="https://webui.stoicdreams.com">
        A vanilla JavaScript web component framework, with about 70 components, a data binding system, and Rust WebAssembly workers for heavy processing. Pages are written in markdown, and components load themselves on first use, so a new site starts with almost no boilerplate.

        **JavaScript, HTML, CSS, Rust, WebAssembly**

        [Read the case study](/case-studies/web-ui)
    </webui-card>
    <webui-card name="A platform for two dozen sites" avatar="layers" theme="primary" link="https://www.stoicdreams.com">
        About two dozen websites, including this one, run on Web UI from one shared CDN. Every push to main runs each site's Playwright tests, checking config, SEO files, links, and that every page loads without errors, and deploys only if they pass. Each release also captures a fresh screenshot of every page, like the ones on this page.

        **GitHub Actions, Playwright, Rust, PowerShell**
    </webui-card>
    <webui-card name="My Fidelity" avatar="cloud" theme="secondary" link="https://www.myfi.ws">
        The Backend as a Service from Stoic Dreams, providing the APIs behind its sites and apps.
    </webui-card>
    <webui-card name="StoicDreams.TestFramework" avatar="test" theme="secondary">
        A testing framework for C# and .NET that standardizes Arrange, Act, Assert tests, with an extension for testing Blazor components built on bUnit.

        **C#, .NET, Blazor, bUnit**
    </webui-card>
</webui-cards>
