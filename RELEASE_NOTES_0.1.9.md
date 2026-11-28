# FileMerge PDF 0.1.9 — aarch64 (ARM) release

Release date: 2026-11-28

This release adds the **aarch64 / arm64** package for TOS 7. Functionality is
the same as 0.1.8; the x86_64 App Center listing remains on 0.1.8.

## Package

| File | Architecture | Size | SHA-256 |
| --- | --- | ---: | --- |
| `filemerge-pdf_0.1.9_aarch64.deb` | arm64 | 6,883,608 bytes | `f5757f20c3fdfb3d7e61abcdcc4b609278ec28042b3a427f777349f0d9245213` |

Build: `python3 build.py --platform aarch64` (TOS 7 single-package Deb layout;
bundled pypdf 7.1.0, Pillow 12.2.0 and typing_extensions 4.16.0 for
`manylinux2014_aarch64` / CPython 3.10).

## Verification

- Backend test suite: 71 tests passed (Linux Python 3.12 with the packaged
  dependency versions).
- Frontend checks: `node --check` on `app.js`, `api.js`, `format.js`,
  `theme.js`; Node tests 14 passed.
- ARM audit NAS (aarch64, TNAS kernel 6.12.58, Ubuntu 22.04 userland,
  Python 3.10.12, LibreOffice 7.3.7):
  - `dpkg -i` installed 0.1.9 (arm64); service active, socket
    `/var/api/filemerge-pdf.sock` created under user `filemerge-pdf` /
    group `allusers`; diagnostics-free postinst.
  - Health endpoint returned `app=filemerge-pdf`, `version=0.1.9`,
    `platform` metadata aarch64, bundled pypdf/Pillow detected.
  - Through the TOS Unix-socket API: created a workspace, imported
    PNG / PDF (2 pages) / DOCX / XLSX, saved an ordered assembly, exported and
    downloaded the merged PDF. Result was 5 pages in the requested order:
    image page, `PDF-PAGE-1`, `PDF-PAGE-2`, `WORD-MARKER`, `EXCEL-MARKER`.
  - Word and Excel were converted by system LibreOffice 7.3.7 in the systemd
    sandbox.
  - Graceful stop removed the socket; start recreated service and socket.
  - `dpkg -P` removed the package, systemd unit, application user and socket.
    Business data is preserved by design on purge and was removed manually
    after the test because it contained only test data.

Not verified in this round: App Center UI disable/uninstall data-retention
paths.

## Install

```sh
sudo dpkg -i filemerge-pdf_0.1.9_aarch64.deb
```

Word/Excel export still requires a system LibreOffice installation
(`libreoffice-writer`, `libreoffice-calc`, and `fonts-noto-cjk` for Chinese).
