# Liber plugins for Claude

A small plugin marketplace for [Liber](https://liberfree.org), the open HTML book format.

| Plugin | Does |
|---|---|
| [liber](plugins/liber) | Makes a Liber book from a DRM-free EPUB (or Word/Markdown) you have the rights to, checks it with libercheck, then saves it or helps you submit it to a bookstore. |

## Install

- **Claude desktop app (Cowork):** Customize › Plugins › Add marketplace, enter `liberfree-org/liber-plugins`, then install **liber**. Or download [liber.plugin](https://liberfree.org/plugin/liber.plugin) and choose Upload plugin.
- **Claude Code:** `/plugin marketplace add liberfree-org/liber-plugins`, then `/plugin install liber@liber`.

Steps with more detail: [liberfree.org/plugin](https://liberfree.org/plugin/).

This repository is a published copy. The source lives in [liberfree-org/liber](https://github.com/liberfree-org/liber) (`plugins/liber`); changes go there. Licence: MIT, The Liber contributors.
