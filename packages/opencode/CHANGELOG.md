# @sveltejs/opencode

## 0.1.18

### Patch Changes

- fix: hide the console window spawned by the update check on Windows ([#330](https://github.com/sveltejs/ai-tools/pull/330))

## 0.1.17

### Patch Changes

- fix: use files as markers to avoid wiping cache when other instances run ([#276](https://github.com/sveltejs/ai-tools/pull/276))

- fix: wipe the right cache folder to autoupdate the plugin in OpenCode v2 ([#270](https://github.com/sveltejs/ai-tools/pull/270))

- feat: add `#key` block skill section ([#280](https://github.com/sveltejs/ai-tools/pull/280))

## 0.1.16

### Patch Changes

- fix: skill transform for newer opencode versions ([#267](https://github.com/sveltejs/ai-tools/pull/267))

## 0.1.15

### Patch Changes

- feat: support OpenCode V2 ([#258](https://github.com/sveltejs/ai-tools/pull/258))

## 0.1.14

### Patch Changes

- chore: use stdio as default server ([#252](https://github.com/sveltejs/ai-tools/pull/252))

## 0.1.13

### Patch Changes

- fix: links in skill references (for real this time) ([#245](https://github.com/sveltejs/ai-tools/pull/245))

- fix: remove special characters from references ([#247](https://github.com/sveltejs/ai-tools/pull/247))

## 0.1.12

### Patch Changes

- chore: show warning for old versions ([#238](https://github.com/sveltejs/ai-tools/pull/238))

- feat: add `autoupdate` option to reinstall the plugin when a new version is available ([#238](https://github.com/sveltejs/ai-tools/pull/238))

- fix: links within references in SKILLS ([#243](https://github.com/sveltejs/ai-tools/pull/243))

## 0.1.11

### Patch Changes

- fix: ship plugin as js files instead of ts ([#236](https://github.com/sveltejs/ai-tools/pull/236))

## 0.1.10

### Patch Changes

- feat: add tui opencode plugin ([#231](https://github.com/sveltejs/ai-tools/pull/231))

## 0.1.9

### Patch Changes

- fix: remove restrictive permissions from subagent ([#219](https://github.com/sveltejs/ai-tools/pull/219))

## 0.1.8

### Patch Changes

- fix: add `server` export to opencode plugin ([`96c50ac`](https://github.com/sveltejs/ai-tools/commit/96c50acae2b4131a6c72d3579a73c44ab9158b18))

## 0.1.7

### Patch Changes

- fix: import `ts` files directly ([#190](https://github.com/sveltejs/ai-tools/pull/190))

## 0.1.6

### Patch Changes

- chore: sync skills from svelte.dev ([#178](https://github.com/sveltejs/ai-tools/pull/178))

- fix: update svelte-file-editor agent to use proper name ([#183](https://github.com/sveltejs/ai-tools/pull/183))

## 0.1.5

### Patch Changes

- fix: merge user-configured svelte-file-editor agent settings ([#176](https://github.com/sveltejs/ai-tools/pull/176))

- feat(opencode): mcp enabled option is passed to opencode ([#171](https://github.com/sveltejs/ai-tools/pull/171))

- feat: allow enabling a specific skill in opencode plugin ([#174](https://github.com/sveltejs/ai-tools/pull/174))

## 0.1.4

### Patch Changes

- feat: `svelte-core-bestpractices` skill ([#162](https://github.com/sveltejs/ai-tools/pull/162))

## 0.1.3

### Patch Changes

- fix: better subagent instructions to use MCP or skill ([#163](https://github.com/sveltejs/ai-tools/pull/163))

## 0.1.2

### Patch Changes

- feat: allow for local opencode config ([#156](https://github.com/sveltejs/ai-tools/pull/156))

## 0.1.1

### Patch Changes

- fix: actually push skills to right config path ([`c2c1b3e`](https://github.com/sveltejs/ai-tools/commit/c2c1b3e5e788b14eea17cd37a83ca55433cc4072))

## 0.1.0

### Minor Changes

- feat: distribute skills through opencode plugin ([#151](https://github.com/sveltejs/ai-tools/pull/151))

## 0.0.3

### Patch Changes

- chore: add README to opencode plugin ([`71295bc`](https://github.com/sveltejs/ai-tools/commit/71295bc11fb7bac6703e655f5fddead29967353c))

## 0.0.2

### Patch Changes

- fix: show toast after a few seconds to avoid race condition ([`57e2d1d`](https://github.com/sveltejs/ai-tools/commit/57e2d1def1f5590d0a3dd6d269ac39f6397ffecf))
