# Thor OS release notes

The release notes of Thor OS, LineageOS for the AYN Thor (`odin2thor`), as the [Thor OS website](https://aynthoros.github.io/changelog) shows them.

The website builds from this repository: it pins a commit of it, so whatever is here is exactly what the site uses. The site's own code is not in this repository.

## Release notes

`changelog/<version>.md` is the full note of a release:
- what's new;
- how to install it;
- the downloads with their sizes and SHA-256;
- the build's details.

The changelog page shows every section except **Install**, since the site has its own install pages, and leaves out the closing disclaimer.

A new release adds `changelog/<version>.md` here first. The website then moves its pin to that commit in the commit that publishes the release.

The format is plain Markdown, limited to what the site renders:
- `##` and `###` headings, paragraphs;
- `-` lists, one level deep;
- tables and fenced code;
- **bold**, `code`, `[links](https://…)` and bare `https://` links.

Only `https://` and site-relative links become links.

## Issues

Problems with Thor OS itself go to [android_device_ayn_odin2thor](https://github.com/AYNThorOS/android_device_ayn_odin2thor/issues).

Thor OS is unofficial and not affiliated with AYN or LineageOS. Licensed under the [Apache License 2.0](LICENSE).
