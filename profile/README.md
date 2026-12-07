English · [Español](README.es.md) · [中文](README.zh-CN.md)

# Planeweaver

The table, the map, the characters and the notes in one place — and every
player holding their own sheet.

Planeweaver is being built for the game master who runs a tabletop RPG
session and wants the table itself to be part of the game. The map goes on
the projector. The fog of war is painted, not redrawn by hand. The
characters, the notes and the campaign stay in one place instead of in four
tabs and a folder called `session 3 (final)`. And each player, on their own
phone, gets their own character sheet: their spells, their notes, their
token on the shared map.

It is written in Rust throughout, offline first, with no account and no
cloud. The players' picture is a **published snapshot** of the document, so
the projector never shows the game master's working copy.

![The Planeweaver desktop client on a battle map, with the fog painted and the party on the map](media/desktop-client.png)

## Where it is now

**The desktop client works.** It is in daily use by its author, and it does
the part that matters most at a table:

- a battle map, projected to a second screen, a TV or a Chromecast receiver;
- real fog of war, painted with a brush and stored as a grid of cells;
- tokens that carry their character's image, label and size;
- a players' view that is a published snapshot: the fog opaque, the
  unexplored map solid black, and the tokens the players may see — the
  others are not on the screen at all;
- campaigns with their maps, characters and notes in one folder;
- no account, no cloud and no network needed to run a session.

The rest of the platform — the mobile companion, the browser client and
online sessions — is what is being built next.

![The Planeweaver platform: the game master's laptop, the projector, each player's phone and an online session, all over one core](media/platform.png)

## The repositories

The repositories are private while the product is finished, so the names
are listed here rather than linked. Each has its own README, in English,
Spanish and Chinese.

| Repository | What it is |
|---|---|
| `planeweaver-core` | the shared Rust core: the map document, the fog of war, the draw list, the wgpu renderer, the store and the extension boundary |
| `planeweaver-desktop` | the desktop client: a GPUI window over that projection, with platform capture, casting and packaging |
| `planeweaver-server` | an optional, self-hostable backend and the WebAssembly web client; a stub today, and not needed to play |
| `planeweaver-mobile` | the Android and iOS companions over the same core through UniFFI; an early scaffold |
| `planeweaver-extensions` | the guest SDK samples, the ABI fixture and the extension catalogue; one entry so far |
| `planeweaver-landing` | the website and catalogue build; private, and not deployed |

The desktop client does not need any of the others to run a session. The
web client, the mobile companions and the extension catalogue are early:
the first is a stub, the second has not run on a device, and the catalogue
lists one sample.

## Status

**Nothing is released yet.** No release has been published, there are no
downloads and no package to install, and the repositories are private while
the product is finished. This page will say so when that changes.

## Licence

The application repositories are AGPL-3.0-or-later, each with its own
`LICENSE`. The guest SDK (`pw-extension-sdk`, in `planeweaver-core`) is
Apache-2.0, and so is the extensions repository, so a third-party extension
can keep its own terms. The artwork is CC BY 4.0; its notice is
`assets/branding/README.md` in the desktop repository. The name Planeweaver and
its icon stay trademarks of the project.

Follow the work in the repositories themselves; there is no other channel.
