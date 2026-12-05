# Who Scene It - read first

Read this file and DEVELOPMENT_HANDOFF.md before editing. Then inspect the current repository, release feed, and releases. This is an Emby Server plugin, not a Windows desktop executable, PowerShell app, hosted website, or Jellyfin plugin.

## Scope and baseline

- Repository: https://github.com/TechSavage1989/whosceneit
- The repository was public with only an initial README at commit c653762c30b37f3bb72ea3a3ac6b68aa7e8eb4b5 when work began.
- Latest maintained/published application: 1.5.2 preview, tag v1.5.2 at 8379e23ce8a55f5d596d2a33961f1b2001468316. Hosted Windows/Linux each passed 87 compiled checks; Linux passed 42 browser checks. Publication 40241415852 succeeded. All six public assets, canonical feed, 63 source files/69 preview hashes, and actual public 1.5.1-to-1.5.2 memory-loaded SDK updater installation/cleanup are verified, including every saved rule field and both state files. Live Emby/Sonarr/Radarr deletion and native event delivery remain unverified.
- User-confirmed working baseline: 1.0.0, tag v1.0.0 at 59d6cfe49406446ee76ca52abc5dd40cc8e91d9a. The user confirmed it works on October 25, 2026. Version 1.1.0 adds the explicitly requested media deletion feature.
- Public source publication and release publication require the user's explicit approval. A repository URL alone does not override that instruction. Do not change visibility, create credentials, or embed tokens.
- Preserve the stable assembly name and installed filename WhoSceneIt.dll and plugin ID b6405a2e-52e6-4218-a014-00a46a65f1f8 across versions. Use the assembly's actual installed location for updates so custom filenames survive.
- Keep reports read-only. The user explicitly approved individual and bulk deletion of watched media and publication of the new build. Deletion must use Emby's native policy checks and library deletion API, an administrator-bound expiring preview, exact-path revalidation, explicit checkbox confirmation, and progress/error reporting. Never delete a TV show folder to implement watched-episode deletion. Never grant permissions or change watch state to make an item eligible. Every plugin endpoint must require Emby's native Admin role.
- No server setup, Codex CLI automation, unattended workers, payment setup, or API-account setup. GitHub CI and an explicitly invoked release workflow are part of the requested build/release scope.

## Version 1.5.3 repository-move bridge

- Unpublished patch 1.5.3 prepares for the transfer of this repository to the TechSavageWorks organization. It changes only updater trust (both owners, bounded feed redirects, github.com owner-to-owner download redirect) and release scripting (publish to $GITHUB_REPOSITORY; release notes from docs/CHANGELOG.md, read before tagging). Plugin ID, AppId, assembly name, feed URL, and manifest links are unchanged. Test-only next-patch fixture is 1.5.4.
- Publish 1.5.3 and let installations take it before the repository is transferred. Copies older than 1.5.3 reject the new owner's URLs.

## Version 1.5.2 rule list and preservation work

- Published application 1.5.2 at source/tag 8379e23ce8a55f5d596d2a33961f1b2001468316, v1.5.2. The user requested clearly listed rules and that updates preserve existing rules. Ongoing source/release publication remains authorized. The user confirmed update detection works after the 1.5.1 feed check; no updater behavior change was needed.
- Saved cleanup rules are visible outside the collapsed editor. List all rules, including disabled/other-owner entries. Only the owner may edit/evaluate. Show stored criteria, enabled state/action, user, schedule/triggers and next/last evaluation without saving or resetting anything. Refresh failures retain the prior list/input and block stale rule actions.
- Keep retention schema 1 and all existing rule fields unchanged. DLL installation, rollback, reload and dashboard-health cleanup must preserve both retention.json and retention.json.bak. Do not recreate or disable existing automatic rules during an update. A missing primary with an existing backup must fail closed instead of creating empty rules or activating obsolete saved automation. Unsupported state must remain intact for review.
- Startup status must count persisted rules, not claim cleanup is disabled when saved enabled rules exist. Preserve explicit edit authorization, native checks, holds, interrupted-run recovery, and schedule semantics.
- Tests embed frozen tests/fixtures/retention-v1.5.1.json with every saved rule field, mixed owners/enabled states, protection/prompts/holds/history. Compare entire deserialized state across memory-loaded DLL upgrades. Verify a restored due review schedule still runs and an injected replacement failure retains rule files. The actual public 1.5.1 binary is pinned for post-publication validation.
- Current unpublished next-patch fixture is 1.5.3. The historical 1.5.1 source's 1.5.2 fixture is not the real 1.5.2 release. Local validation passed 86 quick compiled checks and all 42 browser checks, including timers, with zero build warnings/errors. Exact-source CI 40240801915 passed 87 compiled checks on Windows/Linux and 42 Linux browser checks. Publication 40241415852, all public asset/tag/source/feed checks, and actual public 1.5.1-to-1.5.2 complete-rule-state upgrade verification passed.

## Version 1.5.1 unwatched protection work

- Published version 1.5.1. Local checks passed 84 quick compiled and 39 complete browser checks; exact-source hosted Windows/Linux each passed 85 compiled, with all 39 Linux browser checks. Publication, public assets/feed/source, and actual 1.5.0-to-1.5.1 updater checks passed. The user requested the ability to find and protect unwatched movies/shows/episodes. Ongoing public source and release publication remain authorized.
- The dashboard defaults to All watch states. Unwatched (not started) is a display filter; it does not enable deletion. Keep the prior Started filter available.
- Selection is independent of deletion eligibility. Row/page checkboxes select any unprotected movie/show/episode for Never delete. The selection map retains each report row across pages. Ordinary bulk deletion filters those snapshots through existing completed-only eligibility before creating a fresh native preview. Do not broaden AllowUnwatched or change saved viewing data. Refresh selected row snapshots on successful report reload.
- Keep protected rows out of selection and inherited show protection intact. The 1.5.1 dashboard controller requires watchStateHelp to reject old cached HTML; retain existing script aliases.
- The unpublished next-patch fixture is 1.5.2. Public 1.5.1 must be built from the actual maintained source, never the historical 1.5.0 source's same-numbered fixture. Post-publication transport checks pin the actual public 1.5.0 updater.

## Version 1.5.0 protection and cleanup work

- The user explicitly requested persistent Never delete marks for movies/shows/episodes, automatic cleanup of completed and completed-with-resume media through prompts/schedules/triggers, publication, and configurable removal of empty Sonarr shows. This authorizes the native Emby cleanup entry point and explicitly enabled automatic rules; the older ban on unattended work and per-operation confirmation is superseded only for this feature. No external workers, ChatGPT scheduled tasks, or live target-server setup are authorized or needed.
- Never delete applies to every plugin deletion mode, including AllowUnwatched. Protect by stable ID/exact path, inherit protected series IDs/folder paths to current/future episodes, and recheck under the protection lock before native deletion. Do not change Emby tags, watch flags, access policies, or external application settings to achieve this.
- retention.json and its atomic backup live under Emby's DataPath/WhoSceneIt. Rules are disabled by default and default to review prompts, seven days since last played, and 100 items. Enabled automatic rules require a fresh checkbox authorization when saved; bind them to the real signed-in administrator. Manual Evaluate now always queues a fresh preview/checkbox review.
- Automatic cleanup never enables AllowUnwatched. AllowWatchedResume admits saved positions only for users whose Played flag is true; another user's saved unfinished viewing blocks deletion. Recheck completion, age, owner permissions, full-show state, protection, paths, sessions, and configured service matches. Rule edits/disable stop queued items; the in-flight item may finish.
- Native schedule polling is once per minute, with interval/daily/weekly UTC rules. Playback-stopped and native watched-state changes coalesce for at least 30 seconds with a 15-minute event cooldown. Startup/dashboard triggers are optional; dashboard triggers apply only to the rule owner. Resume progress alone never proves completion. Preserve native SDK collection defaults.
- Persist exact attempted targets before any automatic or reviewed-rule mutation. Interrupted/uncertain attempts remain on durable automation hold; never replay them after restart or lost responses. A held item needs explicit administrator review/checkbox release before a future fresh automatic attempt. Fail closed if protection/journal storage cannot be read or saved. Retain live progress and separate native/service outcomes.
- Sonarr RemoveEmptySeries is false by default, included in frozen integration settings, and independently configurable. Enabled: remove only the exact original series entry after both Sonarr and native Emby contain no episode files, rechecked immediately before one DELETE with deleteFiles=false. Keep the default behavior of retained series and unmonitored removed episodes. Never replay that mutation; verify absence after a lost receipt. No cross-app atomicity or live-service success is claimed.
- Published version 1.5.0; test-only fixture 1.5.1. Local quick suite passed 83 compiled checks and 36 complete browser checks. Exact-source hosted Windows/Linux each passed 84 including timers; Linux passed 36 browser checks. Publication, six public assets/tag/source/feed, and the actual public 1.4.0-to-1.5.0 protected-state upgrade check passed. Do not publish a test fixture. The compiled runner now rejects incomplete zero-exit runs as well as test failures.

## Current deletion-option work

- Published: 1.4.0. The user explicitly requested optional deletion of partially watched/unwatched movies and shows and removal of typed DELETE confirmation. This supersedes the earlier mandatory typed-confirmation and unconditional saved-progress restrictions. Require a checkbox acknowledgement (Confirmed=true) for the frozen preview; never infer consent from the broader watch-state option.
- AllowUnwatched defaults false and is frozen in each administrator-bound preview. With it enabled, selected shows expand into all available scoped episodes; watch-state/resume checks alone are bypassed. Keep administrator/content-deletion policy, user visibility, playing/paused sessions, filesystem/library-root protections, exact fingerprints, and external-service target checks in both modes. Never alter Emby watch state.
- Default previews must continue to preserve unfinished media and every user's saved progress. Each new/retried preview resets acknowledgement. Mode changes clear selections; the UI must explain that saved progress for any user can be included when enabled. Keep real SDK and browser tests for default, opt-in, scope freezing, and missing confirmation.

## Current compatibility and synchronization work

- Published repair: 1.3.0. The new screenshot identifies MissingMethodException for ILibraryManager.FilterItemsToIdsForUser(BaseItem[], User). Current Emby documents a different overload. Use GetItemList with InternalItemsQuery(selectedUser), an exact ItemIds filter, EnforceContentRestriction, and preserved SDK collection defaults. Never bypass visibility to work around SDK differences.
- The user requested Sonarr/Radarr deletion synchronization and added the SDK error as another issue to fix. Keep optional server-configured integrations disabled until URLs/API keys are supplied. Enabled connections require one exact path/size match; Sonarr must cover every episode in a shared file within the selected Emby numbered range. Never match by title alone or delete a Sonarr series for an episode selection.
- Unmonitor/verify first, then revalidate and delete through native Emby, then verify remote cleanup. Radarr DELETE must keep deleteFiles=false. Report Emby deletion separately from external outcomes; there is no atomic transaction across apps and no media rollback. Never automatically replay mutations after a lost response. Cache a failed read for the batch and retain only frozen targets after preview.
- API keys are stored through native plugin configuration, never returned by the integration API or placed in URLs/logs/artifacts. All integration endpoints require native Admin; settings save is blocked during deletion. Only synthetic HTTP/settings/media fixtures may run during development. Do not connect to or delete from real Sonarr/Radarr instances without the user's specific target-server instruction.
- Keep the versioned dashboard resource in Plugin.GetPages and HTML aligned with the application version. Preserve the old script alias and show a reload notice for outdated HTML.

## Deletion feedback repair

- Published repair: 1.2.2. The user's deletion dialog shows an HTTP 500 while loading the read-only preview, before confirmation. Do not claim files were deleted or that the unseen server exception has been reproduced. Decode Fetch Response error bodies and XHR errors, show precise no-start/unknown/active/final states, and never replay a destructive request on transport failure.
- Keep real service-method coverage with the native IRequest/IAuthorizationContext shape; the signed-in actor remains separate from the selected report user. A failed preview has no executable token. Per-item inspection failures stay blocked and visible. Progress only counts completed, blocked/skipped, or failed items as processed; identify any in-flight item separately.

## Report-query repair

- Published repair: 1.2.1. The user's screenshot confirms 1.2.0 is loaded but its report request fails. The 1.2.0 unscoped report sets AncestorIds to null instead of retaining the SDK's default empty array. Preserve native collection defaults; set AncestorIds only for a validated show scope. The SDK regression test catches the old code. The screenshot does not show a native stack trace, so do not claim another server cause is excluded.
- Display structured Emby errors and HTTP status safely as plain text, retain 401/403 guidance, and never acknowledge dashboard health from an unsuccessful or stale report. Keep test coverage for normal and show-scoped queries.

## Watch-progress behavior

- Published version: 1.2.1. The user explicitly requested episode full/partial detection, related features, and publication. Read saved Played, PlaybackPositionTicks, and RunTimeTicks without changing them. A saved position alone never implies completion or a proven rewatch. Keep unknown durations unknown, complete show denominators, scoped episode drilldowns, and watch-state filtering before paging/export.
- Partial playback or saved resume positions for any current user must block ordinary media deletion, including after preview, unless that frozen preview explicitly opted into AllowUnwatched. Never automatically clear progress or change a watch flag to make media deletable.

## Build and test

Use .NET SDK 8 or newer. The plugin must target netstandard2.0. Emby supplies its own runtime and SDK assemblies; install only WhoSceneIt.dll.

    dotnet build src/WhoSceneIt/WhoSceneIt.csproj -c Release
    python scripts/test.py --real-timer
    npm ci
    npx playwright install chromium
    npm run test:ui -- --real-timers
    python scripts/package.py

The C# test runner generates an unpublished next-patch DLL to exercise upgrades from the current version (1.5.4 for the 1.5.3 source). Never publish a test-artifacts fixture. Version 1.5.3 must be built from this source; never publish an upgrade-test fixture. The real timer test takes about five minutes. Browser tests use synthetic data and never connect to a user's Emby server. After publication, --published-upgrade reproduces the public 1.0.0 memory-loaded entry-point failure and one-time manual bootstrap, then exercises the actual public 1.5.1 memory-loaded updater installing the current release, preserving complete saved-rule state and its backup. It never starts Emby.

## Updates and releases

- User-reported 1.0.0-to-1.1.0 installation failed because the entry point used an empty Assembly.Location. Emby may load DLL bytes into memory. The previous explicit-target fixture missed this. Keep the patched lazy target provider and PluginPathResolver: prefer matching native IPlugin.AssemblyFilePath, then a unique matching DLL in PluginsPath, and reject wrong/duplicate/shadow-cache targets. Affected old installations need a manual DLL replacement once; do not claim a feed change repairs already loaded old code.
- Feed: https://raw.githubusercontent.com/TechSavage1989/whosceneit/main/update-manifest.json
- Repository move (1.5.3 bridge): the repository will move from the TechSavage1989 account to the TechSavageWorks organization with the same name. From 1.5.3 the updater trusts exactly these two owners (UpdateIntegrity.TrustedRepositories, case-sensitive like the rest of the URL checks): the manifest Repository with release links under that same repository, github.com release-download hops under either owner (GitHub's old-to-new redirect), and at most three raw.githubusercontent.com feed redirects under either owner's /whosceneit/ path. Every other owner, host, scheme, port, and extra hop is rejected. Keep UpdateIntegrity.Repository, FeedUrl, and package.py's manifest Repository/links on TechSavage1989 until installations older than 1.5.3 no longer matter: they accept only that owner and rely on GitHub's redirects. scripts/release.py publishes to $GITHUB_REPOSITORY (either owner only).
- Use three-part release versions, four-part matching assembly/file versions, and immutable vMAJOR.MINOR.PATCH tags. Never replace assets under a published version.
- The server-owned timer checks on startup and every five minutes. Browser focus checks require two minutes since the last attempt; manual checks have a 30-second cooldown. Preserve single-flight, ETags, cached results, backoff, and Retry-After behavior.
- No automatic downloads or unsolicited restarts. Installation is an explicit administrator action. Block installation/restart during playback, library scans, running scheduled tasks, and active plugin reports.
- Validate the exact repository, HTTPS URLs and redirect hosts, size, SHA-256, PE DLL header, assembly name, and version. A digest is not publisher signing. Updates use a single DLL, never an archive.
- Stage on the destination filesystem, verify before and after atomic replacement, restore the old DLL on replacement failure, and retain one rollback DLL in Emby's data directory. The updater must never remove settings or media data. The separately confirmed media-deletion feature has no media rollback.
- Do not claim an Emby update is healthy merely because a file was replaced. Disclose the limits of server load checks, browser checks, and platform testing.
- The release workflow is manually invoked after approval. It creates a draft, uploads and verifies all assets, publishes, verifies the public DLL hash, then advances the feed. No feed may point at a missing asset.

## Handoff and validation

Update DEVELOPMENT_HANDOFF.md, docs/CHANGELOG.md, and docs/VALIDATION.md after meaningful changes. Record source/ref, version, feed, settings/data paths, checks actually performed, and limitations. Keep credentials, runtime downloads, test servers, local absolute paths, and test data out of release artifacts.

Automated Emby startup validation was blocked by automatic approval review because Emby attempted an external public-IP lookup. Do not bypass that rejection or silently repeat the blocked test. The user subsequently confirmed 1.0.0 works. Automated live Emby deletion/authentication/restart, loaded-DLL behavior on Windows, and Docker/NAS remain unverified. SDK and temporary-file deletion checks do not constitute a real-library deletion test. See DEVELOPMENT_HANDOFF.md for release state and exact checks.

## Repository layout contract

Keep the root limited to the entries in `scripts/check_layout.py`. Put implementation in the existing source directories, tests in `tests/`, automation in `scripts/` or `tools/`, and longer documentation/evidence in `docs/`. Do not add generated builds, logs, dependency trees, or versioned notes to the root. Any deliberate layout change must update the guard, all build/test/package path consumers, and this handoff in the same change. Run `python scripts/check_layout.py` before committing; CI and packaging enforce it. Preserve public executable/DLL/archive names and update endpoints.

## Repository standards (all contributors and AI tools)

This repository follows the shared TechSavage1989 standard in [`docs/REPOSITORY_STANDARDS.md`](docs/REPOSITORY_STANDARDS.md), the same file in every app repository. Read it before changing anything. In short:

- **README:** centered header (real icon, one `<h1>`, tagline, quick links Download · Get started · Features · Screenshots · Updates · Development, hero image), then the standard section order. Update it in the same pull request as any user-visible change.
- **Screenshots:** real captures with fictional data in `docs/images/` (`hero.png` + kebab-case names). Recapture any screenshot a UI change makes stale, in the same pull request.
- **Layout:** compact root; respect the root allowlist and checks above. Never commit build output, binaries, archives, logs, caches or secrets.
- **Branches:** short-lived `feat/` `fix/` `docs/` `chore/` `release/` branches, one focused change per pull request, merge only on green checks, delete the branch after merging.
- **Instructions:** this file is the single source of project rules for every tool; `CLAUDE.md` imports it. Add new rules and gotchas here.

Where this file's project-specific rules differ from the shared standard, this file wins; an enforced check script wins over both.
