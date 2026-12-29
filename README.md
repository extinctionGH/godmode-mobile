# GodMode Mobile

An unofficial Android development fork of [T3 Code](https://github.com/pingdotgg/t3code). Independent of T3 Tools, Inc. No affiliation or endorsement.

## First milestone

In the Android app choose **Settings > Connections > Desktop**. This opens the separately installed GodMode Remote app. Choose **Live** there to use its existing pairing and control approval flow. Return through Android Recents. Without the companion the action displays a setup message.

The launcher sends no address, credentials or commands. This repository does not include a remote desktop server or the private companion. Embedded video, floating controls and picture-in-picture are future work. No installable release yet.

## Development

Start with the [mobile source guide](apps/mobile/README.md). Build locally with the development variant. Upstream prebuilt clients do not contain this fork's native bridge. The Android packages are `dev.godmode.mobile.dev`, `dev.godmode.mobile.preview` and `dev.godmode.mobile`. Upstream over-the-air updates and Android hosted link handling are disabled. Hosted services, notifications and sign-in require independent configuration and verification.

This is an Android prototype. Do not publish inherited iOS, desktop or web targets or reuse upstream service credentials. Review remaining upstream UI references and third-party licensing before distributing a build.

## Attribution

Upstream source is covered by the [MIT license](LICENSE). The upstream [trademark policy](TRADEMARK.md) applies to its marks and assets.
