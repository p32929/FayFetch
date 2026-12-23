# Changelog

What changed in fayfetch, newest first. Versions are the ones published on npm. Only the versions that have a matching change in this repository are listed; the other npm versions between them are folded into the next listed one.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a Sponsor button (Buy Me a Coffee), a funding link, a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## [1.0.20] - 2021-07-02

### Changed

- Published as plain JavaScript again.

## [1.0.13] - 2021-01-29

### Changed

- The package's main file is now `index.js`, and only the files that are needed are published.

### Fixed

- Fixed errors by rewriting the package as one plain JavaScript file; the separate ES6 file was removed.

## [1.0.4] - 2021-01-23

### Added

- First version: a tiny wrapper around node-fetch that makes API calls one line each: `get`, `post`, `put`, `deletee`, `upload` and `uploadUsingFormData`.
- Pass params, headers and body as plain objects and get `(status, jsonData, ok)` back in a callback.
- Docs: README with install steps and examples.
