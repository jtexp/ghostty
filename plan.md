# macOS Vertical Tabs Implementation Plan

## Status

- [completed] 1. Create `plan.md` and track milestones.
- [completed] 2. Add `macos-tab-layout` config parsing and tests.
- [completed] 3. Add vertical sidebar view/model refresh behavior.
- [completed] 4. Wire select, new, and close actions.
- [completed] 5. Hide native horizontal tab bar in vertical mode.
- [completed] 6. Run targeted validation and record results.
- [completed] 7. Add a window-level tab bar appearance hook so AppKit late-added native tab bars are hidden in vertical mode.
- [completed] 8. Replace delayed new-tab hiding with an event-driven window hook that rejects AppKit's native tab-bar accessory in vertical mode.
- [completed] 9. Refresh vertical tab sidebars across the tab group when any tab title changes.
- [completed] 10. Remove the untracked generated Zig package cache from the working tree.
- [completed] 11. Make the full vertical tab row clickable for tab selection.

## Notes

- Keep native `NSWindowTabGroup` as the source of truth.
- V1 is macOS-only: `macos-tab-layout = horizontal|vertical`, default `horizontal`.
- V1 sidebar scope: select tabs, create tabs, close tabs.
- Added Zig config enum/default and Swift config getter/tests.
- Added SwiftUI vertical sidebar backed by native `NSWindowTabGroup` windows.
- Added controller sync to hide the native tab bar while vertical layout is active.
- Installed Nix via the Determinate installer and used Ghostty's dev shell for validation.
- `git diff --check` passed.
- `nix develop` provides `nu` 0.110.0 and SwiftLint 0.62.1.
- The dev shell contains Zig 0.15.2, but Homebrew Zig 0.16.0 appears earlier in inherited PATH; validation prepends the Nix Zig 0.15.2 path explicitly.
- `zig build -Demit-macos-app=false` passed with Zig 0.15.2.
- `swiftlint lint --strict` passed.
- `macos/build.nu --action test` passed.
- Added a retry path from `TerminalWindow.addTitlebarAccessoryViewController` to re-hide the native AppKit tab bar when it is attached after the controller's initial sync.
- After the late tab-bar hook change, `git diff --check`, `swiftlint lint --strict`, `zig build -Demit-macos-app=false`, and `macos/build.nu --action build` all passed.
- Removed delayed new-tab syncs and changed `TerminalWindow.addTitlebarAccessoryViewController` to consume the native tab bar accessory before it is attached when `macos-tab-layout = vertical`.
- After replacing timing-based hiding, `git diff --check`, `swiftlint lint --strict`, `zig build -Demit-macos-app=false`, and `macos/build.nu --action build` all passed.
- Fixed stale vertical sidebar titles by refreshing all tab-group controllers after applying a window title change.
- Removed untracked `zig-pkg/` generated cache content so it cannot be committed with the feature.
- After the review fixes, `git diff --check`, `swiftlint lint --strict`, `zig build -Demit-macos-app=false`, and `macos/build.nu --action build` all passed.
- Changed vertical tab rows to select on the full row hit target instead of only the title text.
- After the row hit-target change, `git diff --check`, `swiftlint lint --strict`, `zig build -Demit-macos-app=false`, and `macos/build.nu --action build` all passed. The first app build attempt overlapped with Zig artifact generation; rerunning it by itself passed.
