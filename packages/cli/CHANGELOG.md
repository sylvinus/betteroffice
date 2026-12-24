# @betteroffice/cli

## 0.2.0

### Minor Changes

- fe9f7d6: Uses the 0.8 DOCX, XLSX and PPTX packages; the CLI also uses `@betteroffice/agents` 0.6. If your project lists any of these packages itself, update them at the same time, so that only one version of each is installed.

### Patch Changes

- a262733: `betteroffice text --format txt` keeps the LaTeX of an equation as written and shows an escaped dollar sign as `$`.
- e8e56db: Typed, pasted and replacement text in DOCX loses characters XML cannot hold, such as form feeds; they may stay if replaced text has some. A vertical tab still splits a paste or is refused. DOCX agent edits and CLI `replace` refuse U+FFFE and U+FFFF.
- Updated dependencies [fe9f7d6]
- Updated dependencies [c642b08]
- Updated dependencies [32facce]
- Updated dependencies [e8e56db]
- Updated dependencies [2a35bca]
- Updated dependencies [31dd46e]
- Updated dependencies [4deee75]
- Updated dependencies [b5e0137]
- Updated dependencies [2a35bca]
- Updated dependencies [fe9f7d6]
  - @betteroffice/agents@0.6.0

## 0.1.0

### Minor Changes

- f30a042: Publish the `betteroffice` command-line tool on npm. It reads, searches, edits, verifies and renders DOCX, XLSX and PPTX files, using the native engine where it installs and WebAssembly otherwise.

### Patch Changes

- Updated dependencies [f711c55]
- Updated dependencies [1ed63f5]
- Updated dependencies [2b0bd09]
- Updated dependencies [75e9e39]
- Updated dependencies [6015bd7]
- Updated dependencies [0069752]
- Updated dependencies [8118d9a]
- Updated dependencies [ed1cf7f]
- Updated dependencies [44ff013]
- Updated dependencies [fa0b02d]
- Updated dependencies [f06f91d]
  - @betteroffice/agents@0.5.0
