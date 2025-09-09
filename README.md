# scratch-editor: The editor monorepo

This is a source code repository for the packages that make up the editor and a few additional support
packages. Use this if you'd like to contribute to development.

## What's in this repository?

The `packages` directory in this repository contains:

- `scratch-gui` provides the buttons, menus, and other elements that you interact with when creating and editing a
  project. It's also the "glue" that brings most of the other modules together at runtime.
- `scratch-render` draws backdrops, sprites, and clones on the stage.
- `scratch-svg-renderer` processes SVG (vector) images for use with projects.
- `scratch-vm` is the virtual machine that runs projects.

Each package has its own `README.md` file with more information about that package.

## Affiliation

This repository is not affiliated with Scratch, the Scratch Team, or the Scratch Foundation.

Scratch is a project of the Scratch Foundation. It is available for free at https://scratch.org/

## Donate

[Scratch](https://scratch.mit.edu) is provided free of charge, and we want to keep it that way! Please consider making a
[donation](https://secure.donationpay.org/scratchfoundation/) to support the continued engineering, design, community,
and resource development efforts. Donations of any size are appreciated. Thank you!
