# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0] - 2026-11-29

### Added
- Notes may carry documents: an optional `attachment` (the report PDF case) plus up to 20 extra `files` (photos), stored in the server's blob store under `crm-notes/`, deleted with the note, and cleaned up by the uninstall purge
- A member download for any note's files at `GET /api/mail/crm/notes/:workspaceUid/:uid/file` (per extra file with `?file=N`), permission-checked like any workspace read
- An integration API scope and endpoint for writing them: `ApiKeyScope.NOTES` and `POST /api/mail/crm/integrations/:workspaceUid/notes` (`{ email, body, attachment?, files? }`, files by base64, at most 8 MB each and 24 MB together) - the note is system-authored, lands on the contact's timeline, and the endpoint answers `{ noteUid, contactUid, files }` with the count actually stored
- The notes panel renders every attached file as its own download link

### Fixed
- Fixed the documented signup-form embed failing with 403 `api-105` ("This request is missing a valid CSRF token") for a
  visitor signed into the webmail: the CRM's anonymous endpoints (`/api/mail/crm/public`) now run no auth strategy
  (`@Auth([], false)`), so service-core's CSRF origin allow-list - which holds the deployment's own hosts, never the site
  the form is embedded on - can no longer reject a cross-origin submission whose double-submit pair matches
  (`rapidmx/server#13`)
- Fixed `GET /notes/:uid/file?file=N` answering the wrong file: the parameter now indexes the note's combined file
  list (0 = the primary attachment, 1.. the extras), matching the numbering the notes panel renders; a swapped
  download used to hand one file under the previous file's name

## [0.4.0] - 2026-11-05

### Added
- Added the rule that the more specific agent model assignment wins where categories overlap
- Added the RapidREST Claude Code plugin to the project settings

### Changed
- Publish only from a release tag's own Build, and only once every Build of that commit has finished green
- Record the standing agent model assignments in the project notes
- Move the agent model assignments to the top of the project notes, keeping session history at the bottom
- Update the agent model assignments to JP's revised criteria: Sonnet for general code and review, Opus for architecture, planning, investigation, security and performance, Haiku for simple operations
- Upgrade @rapidrest/core to 6.1.0, @rapidrest/service-core to 2.5.1 and @rapidrest/react to 2.3.0
- Upgrade @rapidmx/restapi to ^0.36.0 and @rapidmx/web-client to ^0.38.1, with the resolutions to match
- Upgrade every other dependency to its latest release, keeping typescript on 6.x
- Install corepack globally before enabling it in CI, since the node:lts images no longer bundle it
- Upgrade @rapidmx/restapi to ^0.37.0 and @rapidmx/web-client to ^0.39.0, with the resolutions to match

## [0.3.0] - 2026-10-24

### Changed
- Publish a prerelease version to npm under the next tag, which npm requires, and a release under latest
- Build the repositories and the collaborating routes of the CRM jobs and routes in @Init hooks
- Build against @rapidmx/restapi ^0.34.0 and @rapidmx/web-client ^0.36.0

## [0.2.0] - 2026-09-30

### Added
- Added a New workspace choice to the CRM's workspace switcher, opening a dialog that creates the workspace and switches to it
- Added members by searching people by name or address, as compose addresses mail, and add several at once
- Added an endpoint that says which of the caller's mailboxes they can send from
- Added release notes for the upcoming release

### Changed
- Show members by name and address, filled in from their own mailbox, rather than by user id
- Choose Send as senders from the mailboxes the caller can send from, with the mailbox's display name prefilled and editable
- Pick the workspace's time zone with the system's time zone picker

[Unreleased]: https://github.com/rapidmx/crm-plugin/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/rapidmx/crm-plugin/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/rapidmx/crm-plugin/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/rapidmx/crm-plugin/compare/v0.1.0...v0.2.0
