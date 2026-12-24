# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

----

## [Unreleased]

### Changed

- Updated GitHub Actions to their latest versions.
- Replaced the archived S3 sync action with the AWS CLI.
- New test report on the workflow run summary, with failed specs printed at the end of the log.

### Fixed

- Snapshot builds from `development` are published as `<version>-snapshot`, including API docs, so they no longer overwrite the stable release.
- Pull request checks no longer run twice.

## [1.0.0] => 2021-JAN-01

* First iteration of this module
