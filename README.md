# spfk-webp

[![Version](https://img.shields.io/github/v/tag/ryanfrancesconi/spfk-webp)](https://github.com/ryanfrancesconi/spfk-webp/tags)
[![Swift](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fryanfrancesconi%2Fspfk-webp%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/ryanfrancesconi/spfk-webp)
[![Platforms](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fryanfrancesconi%2Fspfk-webp%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/ryanfrancesconi/spfk-webp)

WebP output for [spfk-image](https://github.com/ryanfrancesconi/spfk-image)'s image converter.
ImageIO reads WebP but cannot write it, so this package vendors
[libwebp](https://chromium.googlesource.com/webm/libwebp) as source and provides `WebPImageEncoder`.
The C library is also available directly as the `libwebp` product.

## Features

- Encodes at 8 bits per channel; deeper images are reduced
- Reports libwebp's maximum size per side to the converter (`maxPixelSize`)
- The vendored libwebp is an unmodified upstream release

## Concurrency

Swift 6 language mode with strict concurrency checking. An encode is synchronous, owns its own
libwebp configuration and picture, and uses libwebp's multithreaded mode. It does not check for
cancellation, so a started encode runs to completion.

## License

The root `LICENSE` (MIT) covers this packaging only, not libwebp. See
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for libwebp's terms and the attribution an
application that embeds it owes.

## About

[Spongefork](https://spongefork.com) is a small software studio in Portland, Oregon. Founded in [1999](https://spongefork.com/history/) by musician and developer [Ryan Francesconi](https://ryanfrancesconi.com/), Spongefork began as a live audio improvisation instrument of the same name. From 2026, it returns as a home for media tools and experiments for anyone curating collections of sound, photos or video. Alongside the apps, Spongefork shares open source components on [GitHub](https://github.com/ryanfrancesconi).
