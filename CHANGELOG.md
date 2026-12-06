## Change Log

> Hand-maintained from 0.9.0 onward. Every entry from `0.8.1` down was generated
> by `github-changes`, which was removed in the release-hardening work: it ran
> unpinned through `npx`, appeared in neither `devDependencies` nor
> `package-lock.json` (so `npm audit` could not see it), has been unmaintained
> since 2022, and executed during `npm version` on the machine holding publish
> credentials. Commits follow Conventional Commits from that point, so a pinned
> generator can be reintroduced later if wanted.

### 0.9.2 (2026-12-06)

Security dependency update. No source change under `src/`.

- fix: raise the `axios` floor to `^1.22.0`, which requires
  `follow-redirects ^1.16.2`. Earlier `follow-redirects` 1.16.x could keep
  credential headers across a cross-origin redirect (GHSA advisories against
  `>=1.16.0 <=1.16.1`); this library sends the Salesforce access token in
  `Authorization`.
- chore: bump dev dependencies to clear `npm audit` findings: `vitest` and
  `@vitest/coverage-v8` 5.1.2 (`@vitest/mocker`, `vite`), `eslint` 10.16.0
  (`minimatch`, `cross-spawn`), `typescript-eslint` 8.74.0, plus in-range
  lockfile fixes for `markdown-it`, `brace-expansion` and `source-map-js`.
- Known remaining: `typedoc` 0.28.20 pins `minimatch ^10`, still flagged
  moderate. Forcing `minimatch` 11 breaks `npm run docs`; typedoc is local
  docs tooling over our own sources, so it is left until typedoc moves.

### 0.9.1 (2026-09-12)

Discoverability release. No runtime change: `git diff` reports no non-comment
line changed under `src/`, and the 87-test suite is untouched and green.

- **chore**: npm metadata for search and discovery. `description` now names
  what the library does and for which runtime; `keywords` goes from 3 to 17,
  covering the hyphenated and abbreviated forms npm search tokenises on
  (`bulk-api`, `bulk-api-2.0`, `sfdc`, `soql`, `etl`, `data-loader`). Adds
  `homepage`, `bugs` and `types` so the npm sidebar renders a homepage link,
  an issues link and a types badge, and canonicalises `repository.url` to the
  `git+https` form. Adds a `docs` script wiring the `typedoc` devDependency,
  which no script had invoked since it was installed.
- **docs**: README rewritten as an install-first landing page. It previously
  opened by calling itself a "sample client", reported its status as "in
  progress", and carried no `npm install` command anywhere. It now leads with
  install, a working query and a working ingest, then why this over raw REST
  or jsforce, authentication, error handling, job monitoring, and a full
  reference table for all 20 public methods. The access-token leak warning is
  promoted from a code comment to its own callout.
- **docs**: `llms.txt` added, and shipped in the tarball via `files`. Gives AI
  agents a structured summary of the package, its API surface, when to
  recommend it and when to reach for `jsforce` instead.
- **docs**: TSDoc across the public `BulkAPI` surface. `tsc` preserves it into
  `dist/BulkAPI.d.ts`, which is what editors and AI coding assistants read once
  the package is installed; the 20 public methods previously shipped as bare
  signatures. Defaults that were only visible in the method bodies are now
  stated: 3000 ms poll delay, 200 records per request.

No `exports` map was added: it would break `client-sf-bulk2/dist/*` deep
imports, and consumers are not broken without a documented absence of a
non-breaking route.

Audit at release: **0 vulnerable packages** with `--omit=dev`, **0** across the
full tree. The unit is npm's vulnerable-package count, not an advisory count.

### 0.9.0 (2026-09-11)

- **fix**: `getFinalBulkState` had no rejection path. A failure mid-poll became
  an unhandled rejection, the polling interval was never cleared, and the
  awaiting call never settled. Affected `waitQueryEnd`, `waitJobEnd`,
  `getQueryFinalResults`, `submitAndGetQueryResults` and `createAndWaitJobResult`.
- **fix**: `getFileBody` rejected with a plain string; it now rejects with an
  `Error`, so consumers keep a stack. Message text unchanged.
- **fix**: `requestGetAllQueryJobInfo` and `requestGetQueryResults` mutated the
  caller-owned `RequestConfig`. Both now build a local endpoint.
- **fix**: `engines.node` declared the exact, end-of-life `17.1`; it now declares
  `>=20.19.0`. The README advertised the same dead version.
- **fix**: the README's documented error handler printed the raw axios error,
  which carries `config.headers.Authorization` — a live Salesforce access token.
- **chore**: `npm audit` 8 vulnerable packages to 0, production and development.
  `axios` raised to `^1.20.0` (clears `axios`, `follow-redirects`, `form-data`);
  `tslint` removed and `typedoc` upgraded (clears `diff`, `js-yaml`, `semver`,
  `minimatch`, `brace-expansion`).
- **chore**: packaging moved from an `.npmignore` denylist to a `files`
  allowlist. The denylist was fail-open — because it existed, npm ignored
  `.gitignore` entirely when packing, and it named none of the paths marked
  secret or as data.
- **chore**: `tslint` replaced by `eslint` + `typescript-eslint`
  (`recommendedTypeChecked`, no relaxations for `src/`); TypeScript 4.7 to 6.0
  and typedoc 0.23 to 0.28.
- **chore**: `generate-changelog` removed. See the note above.
- **fix**: the four programs under `examples/` printed the raw axios error
  in their `catch` blocks, the same live-token disclosure as the README.
- **chore**: the `types` field was not added, honouring the packaging
  boundary. `dist/index.d.ts` sits beside `dist/index.js`, so TypeScript
  resolves declarations from `main` by convention.
- **test**: first test suite — Vitest + nock, 87 tests, 100% statements,
  functions and lines, 90% branches, with an 80% floor enforced by
  `npm run coverage`. `prepublishOnly` now runs typecheck, lint, test and build.
- **test**: end-to-end suite against a real Salesforce org — 14 tests over
  query, ingest and `MonitorJob`, opt-in via `npm run test:e2e` and excluded
  from the published tarball. Skips when unconfigured, refuses a
  production-looking host, tags every record it creates and deletes them
  afterwards. Verified green against a developer-edition org.
- **BREAKING (types only)**: three exported signatures narrowed to what the Bulk
  API v2 actually returns — `BulkAPI.getQueryResults` and
  `requestGetQueryResults` from `Promise<AxiosResponse>` to
  `Promise<AxiosResponse<string>>`, and `getFileBody` from an implicit
  `Promise<unknown>` to `Promise<string>`. Runtime output is unchanged; only a
  consumer assigning `.data` to a non-string type is affected, at compile time.

### 0.8.1 (2025/08/21 08:34 +00:00)
- [#9](https://github.com/clemb8/client-sf-bulk2/pull/9) Bump axios from 1.7.4 to 1.8.2 (@clemb8)
- [#10](https://github.com/clemb8/client-sf-bulk2/pull/10) Bump form-data from 4.0.0 to 4.0.4 (@clemb8)
- [91ce81b](https://github.com/clemb8/client-sf-bulk2/commit/91ce81b9c56357c8b9c9ffb5152274abc334ac75) Bump form-data from 4.0.0 to 4.0.4 (@dependabot[bot])
- [c2da752](https://github.com/clemb8/client-sf-bulk2/commit/c2da752e6377b3d5d8e731538a7ff82225366850) Bump axios from 1.7.4 to 1.8.2 (@dependabot[bot])
- [#8](https://github.com/clemb8/client-sf-bulk2/pull/8) Bump form-data from 4.0.0 to 4.0.4 in /examples/ingest/ingest-wait-result (@clemb8)
- [8e5801b](https://github.com/clemb8/client-sf-bulk2/commit/8e5801b082a641d81c5ce3dc2149fb4e75451e34) Bump form-data in /examples/ingest/ingest-wait-result (@dependabot[bot])
- [#7](https://github.com/clemb8/client-sf-bulk2/pull/7) Bump axios from 1.6.0 to 1.7.4 (@clemb8)
- [3096942](https://github.com/clemb8/client-sf-bulk2/commit/309694277aa5498fedae6a0abdb5a7fb0d7ab632) Bump axios from 1.6.0 to 1.7.4 (@dependabot[bot])
- [#6](https://github.com/clemb8/client-sf-bulk2/pull/6) Bump follow-redirects from 1.15.5 to 1.15.6 in /examples/ingest/ingest-wait-result (@clemb8)
- [#5](https://github.com/clemb8/client-sf-bulk2/pull/5) Bump follow-redirects from 1.15.4 to 1.15.6 (@clemb8)
- [25dfbf6](https://github.com/clemb8/client-sf-bulk2/commit/25dfbf692c896b26b293da6124c2a03a68c5ac32) Bump follow-redirects in /examples/ingest/ingest-wait-result (@dependabot[bot])
- [5ef3781](https://github.com/clemb8/client-sf-bulk2/commit/5ef37811a5bd6db3e4708ecca8dac83fe3996269) Bump follow-redirects from 1.15.4 to 1.15.6 (@dependabot[bot])
- [#4](https://github.com/clemb8/client-sf-bulk2/pull/4) Bump follow-redirects from 1.15.2 to 1.15.5 in /examples/ingest/ingest-wait-result (@clemb8)
- [#3](https://github.com/clemb8/client-sf-bulk2/pull/3) Bump semver from 7.3.8 to 7.5.4 in /examples/ingest/ingest-wait-result (@clemb8)
- [9e6592c](https://github.com/clemb8/client-sf-bulk2/commit/9e6592cb906949509297a3f8243fb3eb8e085c4f) Bump follow-redirects in /examples/ingest/ingest-wait-result (@dependabot[bot])
- [0bcd854](https://github.com/clemb8/client-sf-bulk2/commit/0bcd8544297047e518bd5a5676f9a7da57a6eb08) Bump semver from 7.3.8 to 7.5.4 in /examples/ingest/ingest-wait-result (@dependabot[bot])
- [#2](https://github.com/clemb8/client-sf-bulk2/pull/2) Bump follow-redirects from 1.15.1 to 1.15.4 (@clemb8)
- [#1](https://github.com/clemb8/client-sf-bulk2/pull/1) Bump axios from 0.27.2 to 1.6.0 (@clemb8)
- [fca4bf1](https://github.com/clemb8/client-sf-bulk2/commit/fca4bf1337998b58e7619b1dd459d75accfe1cbd) Bump follow-redirects from 1.15.1 to 1.15.4 (@dependabot[bot])
- [3f2eda5](https://github.com/clemb8/client-sf-bulk2/commit/3f2eda53ce15eec20422df06f6474d77be6a04e2) Bump axios from 0.27.2 to 1.6.0 (@dependabot[bot])
- [a4e8e3d](https://github.com/clemb8/client-sf-bulk2/commit/a4e8e3d2eb630000b60949926d6cd88dc4c6ecfe) delete package lock json to avoid security alert (@clemb8)

### v0.8.0 (2023/02/11 17:05 +00:00)
- [bf90b7c](https://github.com/clemb8/client-sf-bulk2/commit/bf90b7ce495c62e0004bf22fe06bd0de9649fad9) 0.8.0 (@clemb8)
- [af5c315](https://github.com/clemb8/client-sf-bulk2/commit/af5c315beec3579c3ebe1b9418a0c650bf3391d4) npx githug changes (@clemb8)
- [1b6a51b](https://github.com/clemb8/client-sf-bulk2/commit/1b6a51b9f52b0d382fabbbe885ff8565e8ad7d12) Add MonitorJob Event Emitter (@clemb8)

### v0.7.5 (2022/08/22 16:50 +00:00)
- [0e4fa72](https://github.com/clemb8/client-sf-bulk2/commit/0e4fa7256fcacb76e181b819d9b4add02a79f51b) 0.7.5 (@clemb8)
- [017bf9c](https://github.com/clemb8/client-sf-bulk2/commit/017bf9c6bd04b939c9f1a25060b79d9eed2a50e0) Add types node (@clemb8)

### v0.7.4 (2022/08/22 16:49 +00:00)
- [3004690](https://github.com/clemb8/client-sf-bulk2/commit/3004690cd82254a32b917a87becd402ec2b88df1) 0.7.4 (@clemb8)
- [662ca81](https://github.com/clemb8/client-sf-bulk2/commit/662ca810e4026847bc548ecfdeb8f1007b7f0e3b) Adjust metadata (@clemb8)
- [cbba4df](https://github.com/clemb8/client-sf-bulk2/commit/cbba4df865ec01ba22a6423be3f1c0b363ab1b44) Add example (@clemb8)
- [c24b44d](https://github.com/clemb8/client-sf-bulk2/commit/c24b44d0baa74c0d16f98e4a7da0fd0eb89e8768) Add some metadata (@clemb8)

### v0.7.3 (2022/08/19 09:07 +00:00)
- [fe2d894](https://github.com/clemb8/client-sf-bulk2/commit/fe2d8948edd0cb28ad0aa561bc299100ccb1fc74) 0.7.3 (@clemb8)
- [3a96613](https://github.com/clemb8/client-sf-bulk2/commit/3a96613b26259242180741baef04685e73c84ee9) fix example (@clemb8)

### v0.7.2 (2022/08/19 08:55 +00:00)
- [d05b629](https://github.com/clemb8/client-sf-bulk2/commit/d05b629be8b2540f0ca8e0827b97719dfe06e26d) 0.7.2 (@clemb8)
- [a40f157](https://github.com/clemb8/client-sf-bulk2/commit/a40f157ca1c8ab63c788984325e67468953ced6a) fix get result import (@clemb8)

### v0.7.1 (2022/08/19 08:00 +00:00)
- [7566640](https://github.com/clemb8/client-sf-bulk2/commit/7566640d81f7019c01a35824fd58a30b6f4b3597) 0.7.1 (@clemb8)
- [78ebcb4](https://github.com/clemb8/client-sf-bulk2/commit/78ebcb48f16a849e49a02e127a311e22762ff846) fixes lint (@clemb8)

### v0.7.0 (2022/08/19 07:56 +00:00)
- [d2fff12](https://github.com/clemb8/client-sf-bulk2/commit/d2fff1267a8d76f40b92a89cdbf30f08ed810e68) 0.7.0 (@clemb8)
- [48090dd](https://github.com/clemb8/client-sf-bulk2/commit/48090dd7aea46e0f6f9e47c30bb919ded6266939) Add example ingest (@clemb8)
- [e9591fa](https://github.com/clemb8/client-sf-bulk2/commit/e9591fac082e3bae0cc948742d5ba7dbd64e377b) Add one line import (@clemb8)
- [ba97afb](https://github.com/clemb8/client-sf-bulk2/commit/ba97afbef873f42368c42903999f93f7453f5886) Fix code Readme (@clemb8)

### v0.6.0 (2022/08/18 20:19 +00:00)
- [37f3c63](https://github.com/clemb8/client-sf-bulk2/commit/37f3c63d539daed8f5d73dc0e1d28dfa43180593) 0.6.0 (@clemb8)
- [34c2526](https://github.com/clemb8/client-sf-bulk2/commit/34c252610fa66d0cccc0201089dadb4a9eae6a8b) add getFileBody for uploading data (@clemb8)
- [cf0603d](https://github.com/clemb8/client-sf-bulk2/commit/cf0603d26a1900a73e89ae0379ba2a189c0f6642) Update README.md (@clemb8)

### v0.5.2 (2022/08/18 18:24 +00:00)
- [a93d7d9](https://github.com/clemb8/client-sf-bulk2/commit/a93d7d9f6488f6648593bd6481c5af5572e42a0b) 0.5.2 (@clemb8)
- [194f918](https://github.com/clemb8/client-sf-bulk2/commit/194f9181ee679fcd0dbdca27f82aaaec92ec706b) try with no source map (@clemb8)

### v0.5.1 (2022/08/18 18:22 +00:00)
- [e45c391](https://github.com/clemb8/client-sf-bulk2/commit/e45c391bb61efa70ed0285c417a58143f1907e27) 0.5.1 (@clemb8)
- [f843e45](https://github.com/clemb8/client-sf-bulk2/commit/f843e45088eecaf38d45c99f58118adfac3f5ab6) fix package (@clemb8)
- [5f31d28](https://github.com/clemb8/client-sf-bulk2/commit/5f31d28d3ace5ecc0551b3c65707ea4bcb86277c) Adjust example (@clemb8)

### v0.5.0 (2022/08/18 18:03 +00:00)
- [fe8aaf0](https://github.com/clemb8/client-sf-bulk2/commit/fe8aaf041f93e109301112d2a957102ba549f577) 0.5.0 (@clemb8)
- [3ef44fc](https://github.com/clemb8/client-sf-bulk2/commit/3ef44fc533ef9578dfaa23a4797870efdf7e25fc) Add more examples (@clemb8)
- [b33e983](https://github.com/clemb8/client-sf-bulk2/commit/b33e983f4d86cd4de607bebbbe840d249e3748fa) getAllRecords to public (@clemb8)
- [e7c0671](https://github.com/clemb8/client-sf-bulk2/commit/e7c0671292747af0d9dbfde7977b8c9403cf34c0) delete dist (@clemb8)
- [58d3d1b](https://github.com/clemb8/client-sf-bulk2/commit/58d3d1bd66709ffc403ea0836af044668af408b7) Add first example (@clemb8)
- [f214f5f](https://github.com/clemb8/client-sf-bulk2/commit/f214f5f851f1df02a97605e3946ad5fb3a9ecae7) update readme (@clemb8)

### v0.4.2 (2022/08/18 17:27 +00:00)
- [b461009](https://github.com/clemb8/client-sf-bulk2/commit/b461009e6a3abf36f7233176f6947f692fe3f226) 0.4.2 (@clemb8)
- [a3983c7](https://github.com/clemb8/client-sf-bulk2/commit/a3983c7786c3b902cd3e28dd7990f7781e4a69d8) modify tsconfig (@clemb8)

### v0.4.1 (2022/08/18 17:06 +00:00)
- [022289f](https://github.com/clemb8/client-sf-bulk2/commit/022289f737a33e7d09995ac11fc808c9177d6c39) 0.4.1 (@clemb8)
- [9688732](https://github.com/clemb8/client-sf-bulk2/commit/968873299be61551e5b34b9e3891c7a0d84ecc83) Adjust packaging (@clemb8)

### v0.4.0 (2022/08/18 16:59 +00:00)
- [0f6fe5e](https://github.com/clemb8/client-sf-bulk2/commit/0f6fe5e430dfa3f6e3574ea754fdbaada715f954) 0.4.0 (@clemb8)
- [09794ac](https://github.com/clemb8/client-sf-bulk2/commit/09794ac70e9a8f38886b666f6d712813d57c6e0b) Add code typescript (@clemb8)
- [b73a9ae](https://github.com/clemb8/client-sf-bulk2/commit/b73a9aed41278fa79cb2c2420056af51eea0f923) Refactor names (@clemb8)
- [0f31d22](https://github.com/clemb8/client-sf-bulk2/commit/0f31d2207f2f67ea8b097f1f4ee5a59ba6aa2e45) Merge branch 'main' of github.com:clemb8/client-sf-bulk2 into main (@clemb8)

### v0.3.0 (2022/08/18 14:40 +00:00)
- [550becf](https://github.com/clemb8/client-sf-bulk2/commit/550becf3c2f78e1985171797870307e768a96fd6) 0.3.0 (@clemb8)
- [13bcc11](https://github.com/clemb8/client-sf-bulk2/commit/13bcc111bfbe883e9b9d887e5540da3af6283702) Update README.md (@clemb8)
- [833b66b](https://github.com/clemb8/client-sf-bulk2/commit/833b66ba591cd626d96fe86b40962c55d8dfa6ff) Update README.md (@clemb8)
- [5eee0a3](https://github.com/clemb8/client-sf-bulk2/commit/5eee0a318ed21c6ae1227345a2dd2e25f4eb5347) Update README.md (@clemb8)
- [259cee7](https://github.com/clemb8/client-sf-bulk2/commit/259cee75285b5b7975f10ed82c1e43671131e65f) Add Readme (@clemb8)
- [19aeda8](https://github.com/clemb8/client-sf-bulk2/commit/19aeda875e40f97bbdd8404ff1e54b839e798cc7) Refactor getFinalQuery (@clemb8)

### v0.2.2 (2022/08/17 20:01 +00:00)
- [296bcbb](https://github.com/clemb8/client-sf-bulk2/commit/296bcbbd7f5086eafa8d56fb24cc66c375fb2d3c) 0.2.2 (@clemb8)
- [05a9edd](https://github.com/clemb8/client-sf-bulk2/commit/05a9eddd3b4e8ea36dbcd12f74536433747cf45b) Fix getting all results (@clemb8)

### v0.2.1 (2022/08/17 15:45 +00:00)
- [79304cc](https://github.com/clemb8/client-sf-bulk2/commit/79304cc9b27641e3e0f2702083004e69d67cc22c) 0.2.1 (@clemb8)
- [bf418ec](https://github.com/clemb8/client-sf-bulk2/commit/bf418ecd2244e0a50b77978df42c8a9e40cc9520) fixing iterateThroughresult (@clemb8)
- [27763ff](https://github.com/clemb8/client-sf-bulk2/commit/27763ffd8a950e8092c9f39e9a54c4595700a609) Refactor class (@clemb8)

### v0.2.0 (2022/08/16 18:04 +00:00)
- [31849bf](https://github.com/clemb8/client-sf-bulk2/commit/31849bf48c9391770417f700a228c72a301b5e6a) 0.2.0 (@clemb8)
- [bb4ce64](https://github.com/clemb8/client-sf-bulk2/commit/bb4ce6416b68286c0d4b8966b26d0d7198a0b1d0) Add query waitforResult method (@clemb8)

### v0.1.0 (2022/08/16 12:29 +00:00)
- [bd31e99](https://github.com/clemb8/client-sf-bulk2/commit/bd31e9925506de4091fd8712a261187f3b2ead0d) 0.1.0 (@clemb8)
- [46c7376](https://github.com/clemb8/client-sf-bulk2/commit/46c737654e86fb5e90c8350410f869732931fc80) add default branch (@clemb8)
- [88f2ad7](https://github.com/clemb8/client-sf-bulk2/commit/88f2ad75fff960c2dbe2c64eb52f2f14b8a04786) add repository (@clemb8)
- [0abf89f](https://github.com/clemb8/client-sf-bulk2/commit/0abf89ff552357aefeed47eb25d040e26366256b) add owner (@clemb8)
- [3670371](https://github.com/clemb8/client-sf-bulk2/commit/3670371ce78e3289d2ee8e4eee24c364fa325aee) Add automatisations versioning (@clemb8)

### v0.0.2 (2022/08/16 12:13 +00:00)
- [4475717](https://github.com/clemb8/client-sf-bulk2/commit/447571726d62949bcb1dcafa57cf68de4df3a6ad) 0.0.2 (@clemb8)
- [51a0233](https://github.com/clemb8/client-sf-bulk2/commit/51a0233ea8ec7ae3698d898c958ef43176c7eb8e) Add npm ignore + package script (@clemb8)
- [6af6519](https://github.com/clemb8/client-sf-bulk2/commit/6af6519514c03abd8365325dd61b785c60835256) Setup project (@clemb8)