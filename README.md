# Liber plugins for Claude

A small plugin marketplace for [Liber](https://liberfree.org), the open HTML book format.

| Plugin | Does |
|---|---|
| [liber](plugins/liber) | Makes a Liber book from a DRM-free EPUB (or Word/Markdown) you have the rights to, checks it with libercheck, and adds notes, a map, a who's who, a glossary, pictures and translations if you want them. Then publishes to Bookstream or saves it anywhere. |

## Install

- **Claude on the web or in the desktop app:** open [claude.ai/customize/plugins](https://claude.ai/customize/plugins), choose **Add › Add marketplace**, enter `liberfree-org/plugins`, then add **liber**. It is saved to your account, so Cowork and Claude Code get it too.
- **Claude Code only:** `/plugin marketplace add liberfree-org/plugins`, then `/plugin install liber@liber`.

Steps with more detail: [liberfree.org/plugin](https://liberfree.org/plugin/).

This repository is a published copy. The source lives in [liberfree-org/liber](https://github.com/liberfree-org/liber) (`plugins/liber`); changes go there. Licence: MIT, The Liber contributors.
