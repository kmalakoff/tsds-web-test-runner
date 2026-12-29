# Changelog

## [1.21.5] - 2026-12-29

### Fixed

- Importing the ES module build from node -e, node -p or a script piped to Node no longer resolves files and dependencies from the current directory (or crashes); it now behaves as it does from a script file.

## [1.21.0] - 2026-10-09

### Fixed

Attempt to restore the temporary installation link after browser setup or test
failure. Report restoration failures to the callback, preserving a sole error
and retaining both errors in operation-first order when both fail.

Filter Linux Rollup optional dependencies by the detected libc using the
installer's selection logic.

Load the default Playwright browser configuration correctly in CommonJS
consumer projects.
