# Paseo Project Cockpit — Implementation Plan

## 1. Goal

Build a standalone Paseo plugin that adds a persistent, contextual Project Cockpit in a second pane on the right side of the Paseo desktop workspace.

The native Paseo sidebar and primary workspace must remain available and unchanged. The intended experience is similar to the persistent right-hand information area in the Codex desktop app, with project context and shortcuts inspired by T3 Code.

Repository: https://github.com/left-code/paseo-project-cockpit

## 2. Product outcomes

The Cockpit should make useful project information and common actions visible without opening chat or navigating away from the active workspace.

Initial information:
- Project name and repository root.
- Host identity (Windows or WSL/Linux, including remote host name where available).
- Workspace directory.
- Git branch and working-tree summary.
- Latest commit.
- Active agents and their status, if supported by public Paseo APIs.
- Configurable links and shortcuts.

Initial actions:
- Open project in VS Code.
- Open a terminal in the project directory.
- Open configured project URLs (repository, documentation, development site).
- Run configured project scripts or commands only through documented, safe Paseo APIs.

Engineering actions such as Plan, Develop, Review and Test are a later, optional integration. Do not hardcode left-dev or any other private workflow.

## 3. Non-goals

- Do not modify Paseo desktop application source.
- Do not replace the native project sidebar.
- Do not implement a general-purpose second workspace or agent chat.
- Do not add a custom shell execution service unless the public SDK requires it and the security model is clear.
- Do not assume one daemon can directly inspect another daemon's filesystem.
- Do not use undocumented/private Paseo internals in the first implementation.
- Do not implement Spaces, project grouping, or unrelated project-management features.

## 4. Primary technical risk: persistent right-hand placement

The highest-risk requirement is to keep a custom plugin panel visible in a separate right-hand pane while preserving the native sidebar and main work area.

Before building the full UI, prove all of the following against the installed/current Paseo desktop and public plugin SDK:
1. A plugin can register a custom workspace panel in the documented Explorer/right-hand location.
2. The panel can open in a split to the right of the primary pane.
3. The native sidebar remains unchanged.
4. The panel can stay visible while the user changes between supported workspace tabs/views.
5. The panel can restore after application restart.
6. The panel can handle active project/workspace changes.
7. Behaviour is consistent when the active workspace belongs to Windows or WSL.

Important: distinguish *panel registration*, *opening into a split*, and *automatic restoration*. Do not infer that support for one implies support for the others. Record the exact APIs and lifecycle behaviour observed in the installed Paseo version.

If automatic restoration is not possible through the public SDK, document the limitation and propose the best supported fallback. Do not use fragile internal APIs without an explicit design decision.

## 5. Technical discovery

Read the current official Paseo plugin documentation and installed SDK declarations before choosing implementation details.

Required research:
- Plugin quickstart and scaffolding command.
- Plugin manifest schema and entry points.
- Current `@getpaseo/plugin` SDK version.
- Workspace panel registration API and supported locations.
- Workspace layout API, including split placement and size.
- Persistence and lifecycle APIs.
- Workspace/project context events and data models.
- Host identity and remote-host APIs.
- Git status APIs, if available.
- Agent registry/status APIs, if available.
- Terminal, VS Code and URL-opening APIs.
- Supported UI components and theming conventions.
- Client/server responsibilities and RPC security model.
- Plugin packaging, installation and upgrade flow.

Use only supported public APIs for the initial implementation. Cite documentation paths or SDK types in the technical findings.

## 6. Proposed architecture

Keep the design small and follow the official SDK template. Do not invent file names or plugin lifecycle methods before inspecting the current scaffold.

Suggested logical separation:
- **Plugin entry/registration:** manifest, activation and panel registration.
- **Cockpit UI:** sections, loading/empty/error states, responsive layout.
- **Workspace context:** current project, workspace and host identity.
- **Git provider:** branch and working-tree data.
- **Actions:** safe, typed action handlers.
- **Configuration:** user/project settings for shortcuts and links.
- **Shared types:** data contracts between client and server, if the SDK uses separate runtimes.

Prefer Paseo-provided workspace and Git state over shell polling. Use event-driven updates where supported. If polling is required, use a conservative interval, avoid duplicate requests and stop polling when the panel is inactive.

## 7. MVP scope

### Phase 0 — API and feasibility spike (must be first)

Deliver:
- A short technical feasibility report.
- Exact SDK version and official API references.
- Minimal plugin scaffold.
- A minimal visible panel.
- Proof of right-side split placement.
- Proof of native sidebar preservation.
- Restart/restore findings.
- Findings for workspace and host context changes.

Acceptance:
- A developer can install the test plugin in Paseo.
- The panel appears in a separate right-hand pane.
- The native sidebar and main work area remain usable.
- Any unsupported behaviour is documented accurately.

Do not proceed to full feature work until this phase is reviewed.

### Phase 1 — Foundation

- Create the plugin with the official Paseo scaffolding tool.
- Add strict TypeScript configuration and lint/test/build scripts consistent with the scaffold.
- Register the Cockpit panel.
- Add a minimal title/header and basic section layout.
- Handle unsupported SDK capabilities gracefully.

Acceptance:
- Plugin builds and installs.
- No TypeScript errors.
- No uncaught runtime errors on activation/deactivation.
- Panel placement matches the Phase 0 findings.

### Phase 2 — Project and host context

Show:
- Project/workspace name.
- Host name and OS/runtime identity, when public APIs expose them.
- Project root path.
- Repository root and remote URL, when available.

Acceptance:
- Context updates when the active project or workspace changes.
- Missing or disconnected host data produces a clear empty/error state.
- Windows and WSL are not confused with each other.

### Phase 3 — Git summary

Show:
- Current branch.
- Working-tree state.
- Counts of changed, added, deleted or untracked files, where available.
- Latest commit subject and relative/absolute time.

Acceptance:
- Correct results for clean and dirty repositories.
- Refresh on relevant Git/workspace events.
- Graceful behaviour outside a Git repository.

### Phase 4 — Shortcuts and resources

Support configurable actions:
- Open VS Code.
- Open a project terminal.
- Open repository URL.
- Open documentation URL.
- Open configured development URL.
- Run a configured script only through a documented Paseo API and a safe, explicit user action.

Acceptance:
- Actions target the active workspace/host, not a hardcoded local path.
- Invalid or unavailable actions show a useful error.
- No arbitrary command execution from untrusted project data.
- User settings survive restart using supported persistence APIs.

### Phase 5 — Optional integrations

Only after the MVP is stable:
- Active agent summary.
- GitHub PR/issue links and status.
- Configurable Plan, Develop, Review and Test actions.
- Optional integration with left-dev through user configuration.

Do not make these features prerequisites for the core Cockpit.

## 8. UI direction

Design for a narrow, persistent right-hand pane.

Suggested order:
1. Project identity: name, host badge and path.
2. Git: branch, dirty/clean state, change counts and latest commit.
3. Quick actions: compact icon/label rows.
4. Resources: repository, docs and configured links.
5. Optional agent/engineering section.

UI rules:
- Match Paseo's native theme and component conventions.
- Use concise labels and clear status indicators.
- Avoid excessive cards, borders and vertical whitespace.
- Keep the most-used actions near the top.
- Support narrow pane widths without horizontal scrolling.
- Include loading, empty, unsupported and error states.
- Do not reproduce T3/Codex branding or assets; use them only as interaction references.

## 9. Cross-host behaviour

The plugin must respect Paseo's host/workspace model.

For each active workspace:
- Resolve the owning host from supported Paseo context.
- Run project-specific operations on that host through documented APIs.
- Do not assume Windows paths are valid in WSL or vice versa.
- Do not assume WSL localhost or filesystem access is identical to Windows.
- Show a disconnected/unavailable state when the host cannot be reached.
- Keep host-specific paths and command configuration scoped to the correct environment.

Test at minimum:
- Windows local workspace.
- WSL/Linux workspace.
- Switching between Windows and WSL workspaces.
- Host disconnect/reconnect.

## 10. Security and reliability

- Use typed SDK APIs and validate all configuration.
- Treat project metadata and URLs as untrusted input.
- Do not execute arbitrary commands from repository files or remote metadata.
- Require explicit user action for commands that change project state.
- Do not expose secrets or environment variables in the panel or logs.
- Avoid storing sensitive data.
- Cancel subscriptions and timers during deactivation.
- Avoid high-frequency polling.
- Do not block the UI while retrieving host data.

## 11. Testing strategy

Use the test framework supplied by the official plugin scaffold where possible.

Tests:
- Unit tests for configuration validation and view-model/data transformations.
- Tests for missing repository and missing Git metadata.
- Tests for disconnected host and unavailable API results.
- Tests for workspace changes and event subscription cleanup.
- Build and typecheck.
- Manual installation test in Paseo Windows desktop.
- Manual test against Windows and WSL daemons.
- Restart and panel restoration test.

Record the Paseo desktop version, daemon version, plugin SDK version and host environment for manual test results.

## 12. Documentation deliverables

- README: purpose, screenshots, requirements, install and configuration.
- ARCHITECTURE.md: runtime boundaries, SDK APIs and data flow.
- IMPLEMENTATION_PLAN.md: this plan, updated as work progresses.
- DEVELOPMENT.md: local setup, build, test and debugging.
- CHANGELOG.md: user-visible changes.

Add a troubleshooting section for panel placement, host connectivity and missing Git data.

## 13. Development workflow for Codex

Work in small, reviewable steps.

For each phase:
1. Inspect the repository and current official docs.
2. State the intended change and API references.
3. Implement only that phase.
4. Run formatting, lint, typecheck, tests and build as available.
5. Inspect the diff for unsupported APIs and unnecessary complexity.
6. Update documentation and the plan.
7. Report completed work, test results, open questions and risks.

Do not silently skip failed checks. Do not claim a feature is supported unless a test or authoritative API reference confirms it.

## 14. Definition of done for the MVP

The MVP is complete when:
- The plugin installs and runs in Paseo.
- The Cockpit appears in a separate right-hand pane.
- The native sidebar remains unchanged.
- The panel displays the active project and host correctly.
- The panel displays Git summary where a repository is available.
- User-configurable shortcuts and links work.
- Windows and WSL workspaces are handled correctly.
- Restore behaviour is tested and accurately documented.
- Build, typecheck and automated tests pass.
- README and development documentation are complete.
