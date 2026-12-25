# Graph Report - gemini-desktop (6dae4a7e)  (2026-12-25)

## Corpus Check
- 308 files · ~0 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 2472 nodes · 5056 edges · 133 communities (109 shown, 24 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 310 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- LinuxX11Adapter
- preload.ts
- vitest
- NotificationManager
- toast/index.ts
- MainWindow
- testIds.ts
- HotkeyManager
- ThemeContext.tsx
- scripts
- OptionsWindow.tsx
- main.ts
- E2E Testing Guidelines for AI Agents
- TabStateIpcHandler
- BaseWindow
- main/utils/constants.ts
- WindowManager
- wdio.base.conf.js
- test-complete
- Architecture Reference
- UpdateManager
- LlmManager
- inputs
- with
- utils/platform.ts
- compilerOptions
- Agent Instructions: Gemini Desktop
- release
- devDependencies
- electron-args.js
- Contributing to Gemini Desktop
- release
- resolve-windows-baseline-installer.cjs
- with
- windows-validate-arm64
- hooks/index.ts
- compilerOptions
- dbusFallback.ts
- package.json
- run-all-e2e-groups.cjs
- steps
- HotkeyIpcHandler
- matrix
- node-llama-cpp.d.ts
- env
- dependencies
- .error()
- AI_AGENT_DOC_INDEX.md
- windows-arm64-build
- AutoUpdateIpcHandler
- TextPredictionIpcHandler
- E2E Wait Patterns: Migration Guide
- eslint.config.js
- name
- artifact-suffix
- IndividualHotkeysContext.tsx
- wdio.release.conf.js
- Recently Shipped
- with
- env
- Gemini Desktop — Native, Private AI Experi
- geminiSelectors.ts
- env
- with
- llmManager.ts
- QuickChatIpcHandler
- injectionScript.ts
- sandboxDetector.ts
- @vitejs/plugin-react
- Privacy Policy
- Security Policy
- Transparency Report
- rename-electron-output.cjs
- ResponseNotificationIpcHandler
- ErrorBoundary
- wdio.release.installer.conf.js
- Test Commands
- e2e-tests-ubuntu
- electron-launch.cjs
- Disclaimer
- Detailed Patterns
- P0/P1 Test Plan: Wayland KDE Global Hotkey
- Checklist
- unit-tests
- QuickChatApp.tsx
- acceleratorUtils.ts
- .registerShortcuts()
- updates
- AlwaysOnTopIpcHandler
- LaunchAtStartupIpcHandler
- InjectionScriptBuilder
- waylandDetector.ts
- dbus-next.d.ts
- compilerOptions
- ARM Linux Headless Testing
- Browser UI Validation Guide
- Test Execution Guidance
- Test Environments & Preconditions
- env
- overrides
- dbus-next
- SmartEnterIpcHandler
- ThemeIpcHandler
- preload/AGENTS.md
- electron-builder.config.cjs
- AI Agent Documentation Index
- Security Release Checklist
- Acceptance Criteria
- build
- coordinated-tests
- e2e-tests-windows
- include
- release-e2e-tests
- clean.cjs
- main/AGENTS.md
- Security Architecture
- Implementation Notes for AI Agent
- windows-publish
- lint-staged
- GitHub Copilot Instructions
- dev-app-update.yml
- concurrently@^9.2.1
- electron-builder@26.8.1
- eslint@^9.39.2
- fast-check@^4.8.0
- @types/react@^19.2.17
- @types/semver@^7.7.1
- @vitest/coverage-v8@^4.1.8
- @wdio/cli@^9.27.2
- @wdio/globals@^9.27.2
- @wdio/types@^9.23.3

## God Nodes (most connected - your core abstractions)
1. `electron` - 67 edges
2. `WindowManager` - 56 edges
3. `react` - 48 edges
4. `PlatformAdapter` - 48 edges
5. `BaseIpcHandler` - 47 edges
6. `scripts` - 46 edges
7. `HotkeyManager` - 44 edges
8. `vitest` - 43 edges
9. `LlmManager` - 41 edges
10. `UpdateManager` - 40 edges
11. `IPC_CHANNELS` - 40 edges
12. `ElectronAPI` - 39 edges

## Surprising Connections (you probably didn't know these)
- `Shortcut Integration` --references--> `useTabKeyboardShortcuts()`  [INFERRED]
  docs/ARCHITECTURE.md → src/renderer/hooks/useTabKeyboardShortcuts.ts
- `Chromium Session Persistence` --references--> `SettingsStore`  [INFERRED]
  docs/ARCHITECTURE.md → src/main/store.ts
- `Why Tests Didn't Catch It` --references--> `InjectionScriptBuilder`  [INFERRED]
  docs/E2E_TESTING_GUIDELINES.md → src/main/utils/injectionScript.ts
- `Unit Test Environment` --references--> `HotkeyManager`  [INFERRED]
  docs/TEST_PLAN_WAYLAND_HOTKEY_P0_P1.md → src/main/managers/hotkeyManager.ts
- `4. Error Handling & Logging` --references--> `GeminiErrorBoundary`  [INFERRED]
  AGENTS.md → src/renderer/components/GeminiErrorBoundary.tsx
- `6. State Management` --references--> `WindowManager`  [INFERRED]
  AGENTS.md → src/main/managers/windowManager.ts
- `🛑 Anti-Patterns & Deprecated Practices` --references--> `ApplicationContext`  [INFERRED]
  AGENTS.md → src/main/ApplicationContext.ts
- `Manager Architecture` --references--> `ApplicationContext`  [INFERRED]
  docs/ARCHITECTURE.md → src/main/ApplicationContext.ts
- `Composition Root` --references--> `HotkeyManager`  [INFERRED]
  docs/ARCHITECTURE.md → src/main/managers/hotkeyManager.ts
- `Composition Root` --references--> `LlmManager`  [INFERRED]
  docs/ARCHITECTURE.md → src/main/managers/llmManager.ts

## Import Cycles
- 2-file cycle: `src/renderer/components/titlebar/Titlebar.tsx -> src/renderer/components/titlebar/WindowControls.tsx -> src/renderer/components/titlebar/Titlebar.tsx`

## Communities (133 total, 24 thin omitted)

### Community 0 - "LinuxX11Adapter"
Cohesion: 0.03
Nodes (25): AppImage-Only Auto-Update vs Manual Update Notice, PlatformAdapter Strategy (LinuxWayland/X11/Win/Mac), Wayland XDG Desktop Portal GlobalShortcuts Bridge, DesktopNameCapableApp, LinuxWaylandAdapter, DEFAULT_WAYLAND_STATUS, DesktopNameCapableApp, LinuxX11Adapter (+17 more)

### Community 1 - "preload.ts"
Cohesion: 0.05
Nodes (58): External Bridge Patch Surface (Preload + IPC + Main), IPC Handler Pattern, electron, { app, BrowserWindow, ipcMain }, fs, path, IPC Handler Pattern, AppIpcHandler (+50 more)

### Community 2 - "vitest"
Cohesion: 0.06
Nodes (32): @testing-library/react, vitest, createLogger, mockLogger, MainLayout(), MainLayoutProps, mockClose, mockMaximize (+24 more)

### Community 3 - "NotificationManager"
Cohesion: 0.06
Nodes (25): Composition Root, Core Manager Families, Dependency Injection Model, Handler Families, IPC Architecture, Late-Bound Managers and Runtime Wiring, Main-Process Composition, Manager Architecture (+17 more)

### Community 4 - "toast/index.ts"
Cohesion: 0.07
Nodes (45): Gemini Web App Iframe Embedding & Header Stripping, framer-motion@^12.42.2, framer-motion, getDisplayName(), LinuxHotkeyNotice(), getDefaultIcon(), Toast(), ToastAction (+37 more)

### Community 5 - "MainWindow"
Cohesion: 0.06
Nodes (4): isInternalDomain(), isOAuthDomain(), MainWindow, QuickChatWindow

### Community 6 - "testIds.ts"
Cohesion: 0.08
Nodes (35): App(), AppContent(), OfflineOverlay(), OfflineOverlayProps, Tab(), TabProps, TabBar(), TabBarProps (+27 more)

### Community 7 - "HotkeyManager"
Cohesion: 0.09
Nodes (21): 6. State Management, HotkeyManager, logger, ShortcutAction, DEFAULT_WAYLAND_STATUS, deepMerge(), SettingsStoreOptions, Window (+13 more)

### Community 8 - "ThemeContext.tsx"
Cohesion: 0.07
Nodes (37): react-dom@^19.2.7, react-dom, Boundary Definition, Canonical Example, Common Mistakes, IPC Communication from Renderer, React Patterns, When You Change Files Here (+29 more)

### Community 9 - "scripts"
Cohesion: 0.04
Nodes (46): scripts, build, build:electron, clean, dev, dist:linux, dist:mac-arm64, dist:mac-x64 (+38 more)

### Community 10 - "OptionsWindow.tsx"
Cohesion: 0.11
Nodes (30): react, CapsuleToggle, CapsuleToggleProps, AboutSection, AutoUpdateToggle, ChatBehaviorSettings, mockElectronAPI, HotkeyAcceleratorInput() (+22 more)

### Community 11 - "main.ts"
Cohesion: 0.10
Nodes (27): Cleanup and Disposal, E2EGlobals, cleanupAllManagers(), crashDumpsPath, distIndexPath, exposeForE2E(), gotTheLock, gracefulShutdown() (+19 more)

### Community 12 - "E2E Testing Guidelines for AI Agents"
Cohesion: 0.05
Nodes (44): Anti-Pattern 1: Re-implementing Production Logic in Test Helpers, Anti-Pattern 2: Returning Assumed/Optimistic Results, Anti-Pattern 3: Bypassing the IPC Layer, Anti-Pattern 4: Testing Window Existence Without Function, Anti-Pattern 5: Comments Containing "Simulating" or "Mocking", Apply the Golden Rule, ARM Headless Linux Notes (AI Agents), Avoid Global State Pollution (+36 more)

### Community 13 - "TabStateIpcHandler"
Cohesion: 0.09
Nodes (21): Active-Tab Reload Flow, Frame Naming and Iframe Ownership, Hydration and Persistence, Shortcut Integration, State Ownership, Tabs Architecture, Title Synchronization Flow, Where to Look in Code (+13 more)

### Community 14 - "BaseWindow"
Cohesion: 0.11
Nodes (14): getPlatformAdapter(), getDevUrl(), getTitleBarStyle(), getDistHtmlPath(), getIconPath(), getPreloadPath(), getTrayIconPath(), logger (+6 more)

### Community 15 - "main/utils/constants.ts"
Cohesion: 0.05
Nodes (38): Google OAuth Shared Chromium Session & Cookies, AI_STUDIO_DOMAIN, AI_STUDIO_URL, APP_ID, APP_NAME, AUTH_WINDOW_CONFIG, BASE_WINDOW_CONFIG, DEV_SERVER_PORT (+30 more)

### Community 16 - "WindowManager"
Cohesion: 0.09
Nodes (3): MenuManager, TrayManager, WindowManager

### Community 17 - "wdio.base.conf.js"
Cohesion: 0.07
Nodes (22): getChromedriverOptions(), baseConfig, chromedriverOptions, __dirname, electronMainPath, SPEC_FILE_RETRIES, SPEC_FILE_RETRY_DELAY_SECONDS, TEST_RETRIES (+14 more)

### Community 18 - "test-complete"
Cohesion: 0.06
Nodes (34): permissions, uses, concurrency, cancel-in-progress, group, build, test, test-complete (+26 more)

### Community 19 - "Architecture Reference"
Cohesion: 0.06
Nodes (31): Architecture Reference, Boundaries to Remember, Bridge Shape, Chromium Session Persistence, Data Persistence, Documentation Rules, Export Flow, External Dependency (+23 more)

### Community 22 - "inputs"
Cohesion: 0.07
Nodes (29): default, description, required, description, required, description, BACKOFF_MULTIPLIER, COMMAND (+21 more)

### Community 23 - "with"
Cohesion: 0.07
Nodes (29): name, permissions, runs-on, steps, jobs, analysis, name, on (+21 more)

### Community 24 - "utils/platform.ts"
Cohesion: 0.13
Nodes (16): GeminiErrorBoundaryProps, GeminiErrorBoundaryState, logger, getNextTabId(), getPreviousTabId(), useTabKeyboardShortcuts(), createRendererLogger(), Logger (+8 more)

### Community 25 - "compilerOptions"
Cohesion: 0.07
Nodes (29): compilerOptions, allowImportingTsExtensions, baseUrl, forceConsistentCasingInFileNames, isolatedModules, jsx, lib, module (+21 more)

### Community 26 - "Agent Instructions: Gemini Desktop"
Cohesion: 0.07
Nodes (21): 1. Languages & Frameworks, 2. Imports, 3. Naming Conventions, 4. Error Handling & Logging, 5. Types, 7. Formatting, Agent Instructions: Gemini Desktop, 🧠 AI Agent Directives (+13 more)

### Community 27 - "release"
Cohesion: 0.08
Nodes (27): permissions, uses, concurrency, cancel-in-progress, group, build, release, test (+19 more)

### Community 28 - "devDependencies"
Cohesion: 0.07
Nodes (28): devDependencies, electron@^39.8.10, expect-webdriverio@^5.6.3, husky@^9.1.7, jsdom@^29.1.1, lint-staged@^16.4.0, prettier@^3.9.4, @testing-library/react@^16.3.2 (+20 more)

### Community 29 - "electron-args.js"
Cohesion: 0.11
Nodes (19): armChromedriverDir, baseAppArgs, chromedriverCapabilities, __dirname, downloadFile(), electronVersion, ensureArmChromedriver(), ensureChromedriverFromElectronRelease() (+11 more)

### Community 30 - "Contributing to Gemini Desktop"
Cohesion: 0.08
Nodes (26): Additional Resources, ARM Linux / Headless Notes, Available Scripts, Closing, Code Style & Linting, Commit Message Format, Contributing to Gemini Desktop, Contributing Workflow (+18 more)

### Community 31 - "release"
Cohesion: 0.08
Nodes (25): permissions, uses, concurrency, cancel-in-progress, group, publish, jobs, build (+17 more)

### Community 32 - "resolve-windows-baseline-installer.cjs"
Cohesion: 0.11
Nodes (18): downloadBaselineAsset(), emitOutputs(), fs, getBaselineKind(), normalizeVersion(), parseArgs(), path, queryReleases() (+10 more)

### Community 33 - "with"
Cohesion: 0.19
Nodes (25): steps, steps, steps, steps, DEBUG, ELECTRON_USE_DIST, FORCE_COLOR, SKIP_BUILD (+17 more)

### Community 34 - "windows-validate-arm64"
Cohesion: 0.10
Nodes (24): linux, macos-arm64, macos-x64, windows-validate-arm64, windows-validate-x64, name, permissions, runs-on (+16 more)

### Community 35 - "hooks/index.ts"
Cohesion: 0.13
Nodes (13): TabIframe(), checkGeminiConnectivity(), GeminiIframeState, logger, useGeminiIframe(), useNetworkStatus(), logger, useOptionsWindow() (+5 more)

### Community 36 - "compilerOptions"
Cohesion: 0.09
Nodes (22): compilerOptions, baseUrl, esModuleInterop, forceConsistentCasingInFileNames, module, moduleResolution, noFallthroughCasesInSwitch, noImplicitAny (+14 more)

### Community 37 - "dbusFallback.ts"
Cohesion: 0.12
Nodes (17): ActivationSignalRecord, clearActivationSignalHistory(), DBusConnection, DBusInterface, DBusMessage, DBusShortcutConfig, ELECTRON_TO_XDG_MODIFIERS, ELECTRON_TO_XKB_KEYS (+9 more)

### Community 38 - "package.json"
Cohesion: 0.09
Nodes (21): author, description, @playwright/test@^1.60.0, @testing-library/jest-dom@^6.9.1, typedoc@^0.28.16, @types/react-dom@^19.1.6, typescript@~5.9.3, @wdio/local-runner@^9.27.2 (+13 more)

### Community 39 - "run-all-e2e-groups.cjs"
Cohesion: 0.11
Nodes (16): killOrphanElectronProcesses(), { execFileSync }, killOrphanElectronProcesses(), buildElectronResult, buildResult, groups, os, platform (+8 more)

### Community 40 - "steps"
Cohesion: 0.10
Nodes (20): description, NODE_ENV, inputs, node-version, name, default, description, required (+12 more)

### Community 41 - "HotkeyIpcHandler"
Cohesion: 0.21
Nodes (3): HotkeyManagerInitialSettings, HotkeyIpcHandler, IndividualHotkeySettings

### Community 42 - "matrix"
Cohesion: 0.13
Nodes (19): strategy, name, needs, runs-on, strategy, timeout-minutes, strategy, name (+11 more)

### Community 43 - "node-llama-cpp.d.ts"
Cohesion: 0.11
Nodes (9): node-llama-cpp, GpuMode, Llama, LlamaCompletion, LlamaCompletionOptions, LlamaContext, LlamaModel, ModelDownloader (+1 more)

### Community 44 - "env"
Cohesion: 0.12
Nodes (16): env, CI, ELECTRON_ENABLE_LOGGING, NODE_VERSION, npm_config_fetch_retries, npm_config_fetch_retry_maxtimeout, npm_config_fetch_retry_mintimeout, publish (+8 more)

### Community 45 - "dependencies"
Cohesion: 0.12
Nodes (16): dependencies, electron-log@^5.4.4, electron-updater@^6.8.9, marked@^18.0.5, react@^19.2.7, semver@^7.8.5, turndown@^7.2.4, turndown-plugin-gfm@^1.0.2 (+8 more)

### Community 47 - "AI_AGENT_DOC_INDEX.md"
Cohesion: 0.21
Nodes (5): Boundary Definition, Canonical Examples, Common Mistakes, Contract Rules, When You Change Files Here

### Community 48 - "windows-arm64-build"
Cohesion: 0.13
Nodes (16): npm_config_arch, windows-arm64-build, windows-x64-build, env, env, release_version, env, name (+8 more)

### Community 51 - "E2E Wait Patterns: Migration Guide"
Cohesion: 0.13
Nodes (15): Available Utilities, Best Practices, Common Migration Examples, Decision Tree: Which Wait to Use?, E2E Wait Patterns: Migration Guide, Example 1: Toast Dismiss Button, Example 2: Always-on-Top Toggle, Example 3: Multi-Window Test (+7 more)

### Community 52 - "eslint.config.js"
Cohesion: 0.13
Nodes (14): eslint-config-prettier@^10.1.8, @eslint/js@^9.39.2, eslint-plugin-react@^7.37.5, eslint-plugin-react-hooks@^7.1.1, eslint-plugin-react-refresh@^0.5.3, globals@^17.7.0, typescript-eslint@^8.62.0, eslint-config-prettier (+6 more)

### Community 53 - "name"
Cohesion: 0.35
Nodes (15): steps, steps, steps, id, if, name, run, shell (+7 more)

### Community 54 - "artifact-suffix"
Cohesion: 0.13
Nodes (15): default, description, type, default, description, type, artifact-suffix, e2e-fail-fast (+7 more)

### Community 55 - "IndividualHotkeysContext.tsx"
Cohesion: 0.18
Nodes (13): DEFAULT_ACCELERATORS, DEFAULT_SETTINGS, HotkeyAccelerators, IndividualHotkeysContext, IndividualHotkeysContextType, IndividualHotkeySettings, IndividualHotkeysProvider(), IndividualHotkeysProviderProps (+5 more)

### Community 56 - "wdio.release.conf.js"
Cohesion: 0.15
Nodes (10): getAppArgs(), linuxServiceConfig, baseElectronService, config, baseElectronService, config, __dirname, SPEC_FILE_RETRIES (+2 more)

### Community 57 - "Recently Shipped"
Cohesion: 0.15
Nodes (12): Future Ideas, Gemini Desktop Roadmap, Near-Term Focus, Recently Shipped, v0.10.0 — Fixes & Updates, v0.11.0 — Startup, Updates & Test Reliability, v0.11.1 — Refresh Continuity & Release Stability, v0.12.0 — Chat Flow & Release Reliability (+4 more)

### Community 58 - "with"
Cohesion: 0.15
Nodes (13): steps, NODE_ENV, env, name, run, uses, with, cache (+5 more)

### Community 59 - "env"
Cohesion: 0.15
Nodes (13): AZURE_CERT_PROFILE_NAME, AZURE_CLIENT_ID, AZURE_CLIENT_SECRET, AZURE_CODE_SIGNING_ACCOUNT_NAME, AZURE_PUBLISHER_NAME, AZURE_SIGN_ENDPOINT, AZURE_TENANT_ID, BASELINE_INSTALLER_PATH (+5 more)

### Community 60 - "Gemini Desktop — Native, Private AI Experi"
Cohesion: 0.15
Nodes (13): 🤝 Contributing, 🌟 Feature Highlights, Gemini Desktop — Native, Private AI Experience, 📥 Installation, ⌨️ Keyboard Shortcuts, ⚖️ Legal, 📄 License, Linux (+5 more)

### Community 61 - "geminiSelectors.ts"
Cohesion: 0.17
Nodes (11): findGeminiElement(), GEMINI_DOMAIN, GEMINI_ERROR_TOAST_SELECTORS, GEMINI_MICROPHONE_BUTTON_SELECTORS, GEMINI_MICROPHONE_ERROR_TEXT, GEMINI_SELECTORS_LAST_VERIFIED, GEMINI_SELECTORS_VERSION, GeminiSelectors (+3 more)

### Community 62 - "env"
Cohesion: 0.17
Nodes (11): GitHub Actions Reusable CI & Release Pipeline, env, CI, NODE_VERSION, npm_config_fetch_retries, npm_config_fetch_retry_maxtimeout, npm_config_fetch_retry_mintimeout, name (+3 more)

### Community 63 - "with"
Cohesion: 0.17
Nodes (12): with, cache, command, draft, fail_on_unmatched_files, files, if-no-files-found, name (+4 more)

### Community 64 - "llmManager.ts"
Cohesion: 0.18
Nodes (10): optionalDependencies, node-llama-cpp@^3.19.0, node-llama-cpp, DEFAULT_MODEL_ID, DownloadProgressCallback, importNodeLlamaCpp(), logger, MODEL_REGISTRY (+2 more)

### Community 66 - "injectionScript.ts"
Cohesion: 0.18
Nodes (10): GEMINI_EDITOR_BLANK_CLASS, GEMINI_EDITOR_SELECTORS, GEMINI_SUBMIT_BUTTON_SELECTORS, GEMINI_SUBMIT_DELAY_MS, DEFAULT_INJECTION_CONFIG, escapeForInjection(), getLogLevelPriority(), InjectionConfig (+2 more)

### Community 67 - "sandboxDetector.ts"
Cohesion: 0.27
Nodes (9): Pre-Hoist Linux Sandbox & Kernel 7+ Guard, getKernelMajorVersion(), hasAppArmorRestriction(), hasSuidSandboxPermissions(), hasUserNamespaceRestriction(), hasUserNamespaceSupport(), isV8SandboxIncompatibleKernel(), shouldDisableSandbox() (+1 more)

### Community 68 - "@vitejs/plugin-react"
Cohesion: 0.18
Nodes (8): __dirname, projectRoot, __dirname, projectRoot, vite@^7.3.5, @vitejs/plugin-react@^5.1.3, vite, @vitejs/plugin-react

### Community 69 - "Privacy Policy"
Cohesion: 0.18
Nodes (11): 1. Data Collection, 2. Local Data Storage, 3. Network Communication, 4. Third-Party Services, 5. Security, 6. Changes to this Policy, 7. Contact Us, Credentials (+3 more)

### Community 70 - "Security Policy"
Cohesion: 0.18
Nodes (11): In Scope, Out of Scope, 🔒 Private Disclosure (Preferred), Recognition, Reporting a Vulnerability, Response Timeline, Scope, Security Policy (+3 more)

### Community 71 - "Transparency Report"
Cohesion: 0.18
Nodes (11): 👨‍💻 About the Developer, �🔐 Data Privacy, 🐧 Linux Security Hardening, � Navigation Security, 🌐 Network Activity, ⚠️ The "GeminiDesk" Malware Warning, Transparency Report, 🛡️ Verify Your Download (+3 more)

### Community 72 - "rename-electron-output.cjs"
Cohesion: 0.20
Nodes (9): destPath, devUpdateYml, distElectronDir, esbuild, fs, path, preloadEntryPath, renameJsToCjs() (+1 more)

### Community 74 - "ErrorBoundary"
Cohesion: 0.18
Nodes (4): ErrorBoundary, ErrorBoundaryProps, ErrorBoundaryState, logger

### Community 75 - "wdio.release.installer.conf.js"
Cohesion: 0.20
Nodes (6): __dirname, projectRoot, baseElectronService, config, __dirname, manifestPath

### Community 76 - "Test Commands"
Cohesion: 0.20
Nodes (10): Coordinated Tests, Debugging D-Bus / Signal Tracking, E2E Tests (local Wayland only), Environment Setup, Integration Tests (Linux), Prerequisites, Test Commands, Troubleshooting (+2 more)

### Community 77 - "e2e-tests-ubuntu"
Cohesion: 0.20
Nodes (10): permissions, name, needs, permissions, runs-on, timeout-minutes, permissions, permissions (+2 more)

### Community 78 - "electron-launch.cjs"
Cohesion: 0.20
Nodes (8): allArgs, child, electronBin, extraArgs, fs, path, { spawn }, userArgs

### Community 79 - "Disclaimer"
Cohesion: 0.25
Nodes (5): Disclaimer, Trademark Notice, User Responsibility, Warranty Disclaimer, What This Application Does

### Community 80 - "Detailed Patterns"
Cohesion: 0.22
Nodes (9): Detailed Patterns, Pattern 1: UI State Changes, Pattern 2: IPC Communication, Pattern 3: Window Transitions, Pattern 4: CSS Animations, Pattern 5: Fullscreen Transitions, Pattern 6: Window Count Changes, Pattern 7: Element Ready for Interaction (+1 more)

### Community 81 - "P0/P1 Test Plan: Wayland KDE Global Hotkey"
Cohesion: 0.22
Nodes (8): Assumptions & Constraints, In Scope, Out of Scope, Overview & Goal, P0/P1 Test Plan: Wayland KDE Global Hotkey Enablement, Related Documentation, Scope: In Scope & Out of Scope, Traceability Map

### Community 82 - "Checklist"
Cohesion: 0.22
Nodes (9): 1) Launch & Status, 2) Portal Dialog, 3) Functional Hotkeys, 4) Failure/Conflict Signals, 5) Persistence, Checklist, Environment, Notes (+1 more)

### Community 83 - "unit-tests"
Cohesion: 0.22
Nodes (8): unit-tests, name, permissions, runs-on, timeout-minutes, jobs, name, permissions

### Community 84 - "QuickChatApp.tsx"
Cohesion: 0.36
Nodes (4): SearchIcon(), SendIcon(), logger, QuickChatApp()

### Community 85 - "acceleratorUtils.ts"
Cohesion: 0.28
Nodes (6): isValidAccelerator(), normalizeAccelerator(), parseAccelerator(), ParsedAccelerator, VALID_KEYS, VALID_MODIFIERS

### Community 86 - ".registerShortcuts()"
Cohesion: 0.36
Nodes (7): P0-1: Partial D-Bus Registration Failure, P0-2: D-Bus Connection Drop During Mid-Registration, P0 Test Cases (Blocking/Critical), P1-1: User Dismissal (Portal Code=1) vs System Error (Code>1), P1-2: Hotkey Toggle During In-Flight Registration, P1-3: Re-Registration Without Cleanup (Session Leak), P1 Test Cases (High Priority)

### Community 87 - "updates"
Cohesion: 0.25
Nodes (7): interval, updates, directory, open-pull-requests-limit, package-ecosystem, schedule, version

### Community 91 - "waylandDetector.ts"
Cohesion: 0.39
Nodes (7): detectDesktopEnvironment(), detectDEVersion(), detectWaylandSession(), getWaylandStatus(), isSupportedDE(), logger, PortalMethod

### Community 92 - "dbus-next.d.ts"
Cohesion: 0.25
Nodes (4): dbus-next, ClientInterface, ProxyObject, Variant

### Community 93 - "compilerOptions"
Cohesion: 0.25
Nodes (7): compilerOptions, allowSyntheticDefaultImports, composite, module, moduleResolution, skipLibCheck, include

### Community 94 - "ARM Linux Headless Testing"
Cohesion: 0.29
Nodes (7): ARM Linux Headless Testing, How It Works, Package Mapping Table, Prerequisites, Quick Start, Running Tests, Troubleshooting

### Community 95 - "Browser UI Validation Guide"
Cohesion: 0.29
Nodes (7): Available URLs, Browser UI Validation Guide, For Full Testing, Overview, What Doesn't Work, What Works, Why This Limitation Exists

### Community 96 - "Test Execution Guidance"
Cohesion: 0.29
Nodes (6): Assertion Strategy, Debugging, For Connection Drop (P0-2), Running Individual Tests, Test Execution Guidance, destroySession()

### Community 97 - "Test Environments & Preconditions"
Cohesion: 0.29
Nodes (5): Coordinated Test Environment, Mock Requirements, Test Environments & Preconditions, Unit Test Environment, MessageBus

### Community 98 - "env"
Cohesion: 0.29
Nodes (7): env, CI, ELECTRON_ENABLE_LOGGING, NODE_VERSION, npm_config_fetch_retries, npm_config_fetch_retry_maxtimeout, npm_config_fetch_retry_mintimeout

### Community 99 - "overrides"
Cohesion: 0.29
Nodes (7): usocket, xml2js, overrides, dbus-next, serialize-javascript, tar, node-gyp

### Community 100 - "dbus-next"
Cohesion: 0.33
Nodes (5): dbus-next@^0.10.2, dbus-next, main(), waitForResponse(), isDBusFallbackAvailable()

### Community 103 - "preload/AGENTS.md"
Cohesion: 0.29
Nodes (6): Boundary Definition, Bridge Pattern, Canonical Example, Common Mistakes, Security Rules, When You Change This File

### Community 104 - "electron-builder.config.cjs"
Cohesion: 0.33
Nodes (3): Linux Packaging Pipeline (AppImage/deb/rpm/tar.gz), Optional Local LLM Text Prediction (node-llama-cpp), windowsBinaryExclusions

### Community 105 - "AI Agent Documentation Index"
Cohesion: 0.33
Nodes (6): AI Agent Documentation Index, Boundary Guides, If You Need To Do X, Read Y Next, Maintenance Rule, Start Here, Testing and Operations References

### Community 106 - "Security Release Checklist"
Cohesion: 0.33
Nodes (5): 🏗️ Build Artifacts, 🛡️ Code & Permissions, 📦 Dependency Audit, Security Release Checklist, 📝 Transparency

### Community 107 - "Acceptance Criteria"
Cohesion: 0.33
Nodes (6): Acceptance Criteria, For All P0/P1 Tests, For Hotkey Toggle Race (P1-2), For Partial Failure (P0-1), For Re-Registration (P1-3), For User Dismissal (P1-1)

### Community 108 - "build"
Cohesion: 0.33
Nodes (6): name, permissions, runs-on, jobs, build, contents

### Community 109 - "coordinated-tests"
Cohesion: 0.33
Nodes (6): name, needs, permissions, runs-on, timeout-minutes, coordinated-tests

### Community 110 - "e2e-tests-windows"
Cohesion: 0.33
Nodes (6): name, needs, runs-on, strategy, timeout-minutes, e2e-tests-windows

### Community 111 - "include"
Cohesion: 0.33
Nodes (6): dist-script, emoji, os, platform, timeout_minutes, include

### Community 112 - "release-e2e-tests"
Cohesion: 0.33
Nodes (6): release-e2e-tests, name, needs, permissions, runs-on, timeout-minutes

### Community 113 - "clean.cjs"
Cohesion: 0.33
Nodes (5): dirs, { execSync }, fs, logs, path

### Community 114 - "main/AGENTS.md"
Cohesion: 0.33
Nodes (5): Boundary Definition, Canonical Examples, Common Mistakes, Manager Pattern, When You Change Files Here

### Community 115 - "Security Architecture"
Cohesion: 0.40
Nodes (5): 🛡️ Automated Checks, 🔒 Data Handling, ⚠️ Known Limitations, Security Architecture, ✅ What We Do

### Community 116 - "Implementation Notes for AI Agent"
Cohesion: 0.40
Nodes (5): Implementation Notes for AI Agent, Mock Structure, References, Test Template, Testing Libraries & Setup

### Community 117 - "windows-publish"
Cohesion: 0.40
Nodes (5): windows-publish, name, needs, permissions, runs-on

### Community 118 - "lint-staged"
Cohesion: 0.40
Nodes (5): lint-staged, config/**/*.{ts,tsx}, scripts/**/*.{ts,tsx}, src/**/*.{ts,tsx}, tests/**/*.{ts,tsx}

### Community 119 - "GitHub Copilot Instructions"
Cohesion: 0.50
Nodes (3): Core Directives, GitHub Copilot Instructions, Where to find more context

### Community 120 - "dev-app-update.yml"
Cohesion: 0.50
Nodes (3): owner, provider, repo

## Knowledge Gaps
- **24 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **How does Gemini Desktop run on Linux without wrapping Google's Windows executable?**
  _Core porting mechanism_
- **Why must sandboxInit.ts be the very first import in src/main/main.ts?**
  _ES import hoisting + Ubuntu 24.04 AppArmor + Linux kernel 7+_
- **How are global hotkeys implemented on Wayland vs X11?**
  _Direct D-Bus XDG Portal bypass vs disabled X11_
- **Where does an external bridge patch attach cleanly?**
  _IPC_CHANNELS, preload contextBridge, BaseIpcHandler, injectionScript_