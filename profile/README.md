English · [Español](README.es.md) · [中文](README.zh-CN.md)

# Planeweaver

Planeweaver projects a D&D battle map onto a second screen — a TV, a projector
or a spare monitor — while the game master keeps the fog, the tokens and the
notes on the laptop. It is an offline-first desktop application written in
Rust: no account, no cloud and no network are needed to run a session, and the
players' view is a published snapshot, so the projector never shows the DM's
working document.

| Repository | What it is |
|---|---|
| [planeweaver-core](https://github.com/planeweaver-app/planeweaver-core) | the shared Rust core: the map document, fog of war, the draw list, the wgpu renderer, the store and the extension boundary |
| [planeweaver-desktop](https://github.com/planeweaver-app/planeweaver-desktop) | the desktop client: a GPUI window over that projection, with platform capture, casting and packaging |
| [planeweaver-server](https://github.com/planeweaver-app/planeweaver-server) | an optional, self-hostable backend and the WebAssembly web client; a stub today, and not needed to play |
| [planeweaver-mobile](https://github.com/planeweaver-app/planeweaver-mobile) | the Android and iOS companions over the same core through UniFFI; an early scaffold |
| [planeweaver-extensions](https://github.com/planeweaver-app/planeweaver-extensions) | the guest SDK samples, the ABI fixture and the extension catalogue; one entry so far |
| [planeweaver-landing](https://github.com/planeweaver-app/planeweaver-landing) | the website and catalogue build; private, and not deployed |

The web platform, the mobile companions and the extension catalogue are early:
the first is a stub, the second has not run on a device, and the catalogue
lists one sample. The desktop client is the product that works today, and it
does not need any of them.

## Status

The desktop client works and is in daily use by its author. **Nothing is
released yet**: no release has been published, there are no downloads and no
package to install. The repositories are private while the product is
finished; this page will say so when that changes.

## Licence

The application repositories are AGPL-3.0-or-later; each carries its own
`LICENSE`. The guest SDK is Apache-2.0
([its licence](https://github.com/planeweaver-app/planeweaver-core/blob/main/crates/pw-extension-sdk/LICENSE)),
and so is the extensions repository, so a third-party extension can keep its
own terms. The artwork is CC BY 4.0
([notice](https://github.com/planeweaver-app/planeweaver-desktop/blob/main/assets/branding/README.md));
the name Planeweaver and its icon stay trademarks of the project.

Follow the work in the repositories themselves; there is no other channel.
