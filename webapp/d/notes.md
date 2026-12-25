<webui-data data-page-title="Notes" data-page-subtitle="How the things I make work"></webui-data>
<webui-data data-page-description="Erik Gassler's articles on how his projects are built, from drawing 3D shapes without meshes to rebuilding a web framework, plus his book, CASE."></webui-data>
<webui-data data-page-next-page='{"name":"About","href":"/about"}'></webui-data>

<webui-pinned-side>
<webui-page-segment elevation="10">

I write about the parts of my projects that were hard to work out, and about how I build them. I also post some articles on [Medium](https://medium.erikgassler.com).

</webui-page-segment>

<webui-page-segment slot="side" elevation="10">

### My book

<app-books cover></app-books>

[What the book is about](/blogs/book_published_for_case_continuous_agile_software_engineering)

</webui-page-segment>

## Latest

<webui-cards card-width="320">
    <webui-card name="The Faryn Demo Is on Steam" avatar="gamepad" theme="primary" link="/blogs/faryn-demo-on-steam">
        December 2026. A free, very early look at the game I'm building on my own engine, and what I'm still working out.
    </webui-card>
</webui-cards>

## How it's made

<webui-cards card-width="320">
    <webui-card name="Drawing Shapes Without Meshes" avatar="stacked-squares" theme="primary" link="/blogs/fabric-engine-shapes-without-meshes">
        How my engine drew Faryn's world from exact shapes on the GPU, with no polygons, and turned it into voxels.
    </webui-card>
    <webui-card name="Rebuilding Web UI" avatar="newspaper" theme="primary" link="/case-studies/web-ui">
        Why I rebuilt my web framework from Rust to plain JavaScript, and how about two dozen sites share it safely.
    </webui-card>
    <webui-card name="Why I developed a new UI framework" avatar="feather" theme="primary" link="https://medium.com/@erikgassler/why-i-developed-a-new-ui-framework-ee5418c217c5">
        The thinking behind Web UI, on Medium.
    </webui-card>
</webui-cards>

## How I build

<webui-cards card-width="320">
    <webui-card name="How I Work" avatar="compass" theme="primary" link="/how-i-work">
        Small changes, automated tests, and shipping as soon as something is ready.
    </webui-card>
    <webui-card name="SoftwareStandards.dev" avatar="globe" theme="primary" link="https://www.softwarestandards.dev">
        My standards and practices in full, with a page for each of the twelve tenets in the book.
    </webui-card>
</webui-cards>

</webui-pinned-side>
