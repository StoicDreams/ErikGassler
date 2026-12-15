<webui-data data-page-title="How I Work" data-page-subtitle="Small, tested changes, shipped continuously"></webui-data>
<webui-data data-page-description="How Erik Gassler builds and runs his projects: small changes, automated tests on every deploy, measured speed, and bugs fixed before anything new."></webui-data>
<webui-data data-page-next-page='{"name":"Notes","href":"/notes"}'></webui-data>

<webui-pinned-side>
<webui-page-segment elevation="10">

I have a game, a desktop app, and about two dozen websites to look after. These are the habits that make that possible.

</webui-page-segment>

<webui-page-segment slot="side" elevation="10">

### Go deeper

I wrote these practices up as a book, and keep them in full on their own site.

<webui-flex gap="2" wrap>
    <webui-link href="/blogs/book_published_for_case_continuous_agile_software_engineering" start-icon="book">The CASE book</webui-link>
    <webui-link href="https://www.softwarestandards.dev" target="_blank" start-icon="globe">SoftwareStandards.dev</webui-link>
</webui-flex>

</webui-page-segment>

## Ship small, ship often

<webui-page-segment elevation="10">

Every change is small enough to review, test, and release on its own. Faryn gets new features and optimizations in hours or days, not in large batches. On my sites, every push to main deploys, so a fix is live as soon as its tests pass.

</webui-page-segment>

## Let tests decide what ships

<webui-page-segment elevation="10">

Shipping often only works if each release is safe. Every site runs its tests before it deploys, and one failure stops it. Web UI can't gain a component without tests, and Faryn's engine checks its shaders in `cargo test`, so a shader error fails the build instead of the game.

</webui-page-segment>

## Fix bugs first

<webui-page-segment elevation="10">

Bugs don't go on a backlog. A bug comes before any new feature, and the fix comes with a test that keeps it from coming back.

</webui-page-segment>

## Treat slow as broken

<webui-page-segment elevation="10">

Speed is a feature, so I set a limit and hold to it. On a reporting portal I built at General Services Corp, every request had to finish in under 100 ms, and anything over 300 ms was an urgent bug.

</webui-page-segment>

## Build it once

<webui-page-segment elevation="10">

A layout used in two places becomes one shared component, so a fix reaches every site at once. Code nobody uses gets deleted, not kept "just in case".

</webui-page-segment>

</webui-pinned-side>
