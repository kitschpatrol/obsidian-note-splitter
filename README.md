<!-- title({ titleCase: true }) -->

# Obsidian Note Splitter

<!-- /title -->

<!-- badges({ githubRelease: true, npm: false }) -->

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/mit)
[![CI](https://github.com/kitschpatrol/obsidian-note-splitter/actions/workflows/ci.yml/badge.svg)](https://github.com/kitschpatrol/obsidian-note-splitter/actions/workflows/ci.yml)
[![GitHub Release](https://img.shields.io/github/v/release/kitschpatrol/obsidian-note-splitter?label=Release)](https://github.com/kitschpatrol/obsidian-note-splitter/releases/latest)

<!-- /badges -->

<!-- short-description -->

**Obsidian plugin to split one note into many based on a delimiter.**

<!-- /short-description -->

<!-- toc({ depth: 2 }) -->

## Table of contents

- [Overview](#overview)
- [Fork changes](#fork-changes)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Settings](#settings)
- [Maintainers](#maintainers)
- [Acknowledgments](#acknowledgments)
- [Contributing](#contributing)
- [License](#license)

<!-- /toc -->

## Overview

Split the active note in Obsidian into separate Markdown files using a delimiter. The default delimiter is a new line, so each nonempty line becomes its own note.

This is a fork of [Obsidian Note Splitter](https://github.com/decaf-dev/obsidian-note-splitter) by [DecafDev](https://github.com/decaf-dev).

This fork is distributed through GitHub releases and will not be published to Obsidian's community plugin registry.

## Fork changes

Changes from the original version this fork was based on:

- **Save beside the source note**\
  Leave [Folder path](#folder-path) empty to save split notes in the same folder as the original note.
- **Optional source deletion**\
  [Delete original](#delete-original) removes the source note only after every split note has been created successfully. Disabled by default.
- **Skip whitespace-only sections**\
  Trim sections before checking whether they are empty, preventing blank notes from being created.
- **Accurate completion notices**\
  Report the number of notes actually created, including when some files could not be saved.
- **Modern settings**\
  Use Obsidian's declarative settings API for all settings. This fork requires Obsidian **1.15.0 or newer**.
- **GitHub distribution**\
  Publish plugin files and an installation ZIP through GitHub releases, with no community registry submission.
- **Development tooling:**\
  Use pnpm, shared lint and formatting configuration, TypeScript build scripts, generated manifests, a demo vault, and mdat-generated README sections. CI checks builds and linting on Linux, macOS, and Windows.

## Quick start

1. **Prerequisites**

   The [Obsidian desktop application](https://obsidian.md/download), version **1.15.0 or newer**.

2. **Plugin installation**

   Download the ZIP from the [latest GitHub release](https://github.com/kitschpatrol/obsidian-note-splitter/releases/latest) and extract the `note-splitter` folder into your vault's `.obsidian/plugins` folder. Restart Obsidian, then enable **Note Splitter** under **Settings → Community plugins**.

3. **Configure**

   Open **Settings → Note Splitter** to choose an output folder and delimiter. The defaults save split notes in the `note-splitter` folder and split on new lines. See [Settings](#settings) for naming and deletion options.

4. **Split a note**

   Open the note you want to split, open the command palette with `Cmd+P` on macOS or `Ctrl+P` on Windows or Linux, and run **`Note Splitter: Split by delimiter`**.

## Usage

### Commands

Note Splitter provides one command, which splits the active note at the configured delimiter and saves each nonempty section as a new note:

**`Note Splitter: Split by delimiter`**

Whitespace at the start and end of each section is trimmed, and empty sections are skipped. At least two nonempty sections are required to split a note.

The original note is kept unless [Delete original](#delete-original) is enabled. The new notes are saved in the configured [output folder](#folder-path).

For example, with the default settings, a note containing:

```text
First note
Second note
Third note
```

produces three notes in the `note-splitter` folder, with a timestamp in each filename. Enable [Use content as title](#use-content-as-title) to name the notes from their content instead.

Frontmatter is ignored when splitting a note. Only the content after the frontmatter block is split, and the frontmatter is not copied into the new notes.

## Settings

### Folder path

Folder to save the split notes to. The default is `note-splitter`.

Setting this field to an empty string will save split notes to the same folder as the original note.

### Delimiter

The delimiter to split by can be configured in the plugin settings. The default delimiter is a new line `\n`.

### Remove delimiter

If enabled, the delimiter is not included in the content of the split notes. If disabled, the delimiter is appended to the end of each split note.

For example, with the delimiter set to a period `.`, the note `This is sentence 1. This is sentence 2.` produces the notes `This is sentence 1` and `This is sentence 2`. With this setting disabled, it produces `This is sentence 1.` and `This is sentence 2.` instead.

Enabled by default.

### Use content as title

If enabled, use the first line of each split section as the name for the new note, cleaning up filename characters and shortening long names. If a note with that name already exists, a unique conflict filename is used. If disabled, a timestamp is used.

Colons are replaced with hyphens, slashes are replaced with spaces, and `^`, `[`, `]`, `#`, and `|` are removed. On Windows, `?`, `<`, `>`, `"`, `*`, and `` ` `` are also removed.

Disabled by default.

### Append to split content

Text to append to the end of each split note. Empty by default.

### Delete original

If enabled, the original note will be deleted after all split notes have been created successfully.

Disabled by default.

## Maintainers

[kitschpatrol](https://github.com/kitschpatrol)

## Acknowledgments

Thanks to [DecafDev](https://github.com/decaf-dev) for creating the original [Obsidian Note Splitter](https://github.com/decaf-dev/obsidian-note-splitter).

<!-- contributing -->

## Contributing

[Issues](https://github.com/kitschpatrol/obsidian-note-splitter/issues) are welcome and appreciated.

Please open an issue to discuss changes before submitting a pull request. Unsolicited PRs are unlikely to be merged.

This repository uses [ksc](https://github.com/kitschpatrol/shared-config) to handle linting and formatting with the usual tools, plus [mdat](https://github.com/kitschpatrol/mdat) for readme placeholder expansion, and [chagent](https://github.com/kitschpatrol/chagent) to maintain the [changelog](changelog.md).

<!-- /contributing -->

## License

[MIT](LICENSE) © DecafDev (Original plugin)

[MIT](LICENSE) © [Eric Mika](https://ericmika.com) (Fork changes)
