# DSH 0.2.3-alpha.4 port report

**Status:** builds, activates on `0.2.3-alpha.4`, and the full upstream test suite passes.
End-to-end dispatch is described under [End-to-end](#end-to-end).

This is a community fork of [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)
(MIT, © DeepSeek Harness Team). The upstream prototype was published on 31 October 2026 and pins
DSH `^0.2.1-alpha.2`. DSH moved on: `SessionController.inspect`, `SessionController.modelCatalog` and
`ConfigFormSnapshot.mode` were removed in 0.2.2, and the webserver route/port shapes changed through
0.2.3. This fork carries the minimum changes needed for the prototype to build and run on the current
alpha line.

## Pins

| Component | Version |
| --- | --- |
| Upstream prototype commit | `8c32a9dc5d72c033816c6a8110b37f40cf94fba4` |
| DSH source | tag `dsh-v0.2.3-alpha.4` (`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`) |
| `@deepseek-ai/cordis` | `4.2.0-alpha.3` |
| `@deepseek-ai/schemastery` | `3.20.0-alpha.3` |
| Node | 26.7.0 (engines: `^22.19.0 || >=24.0.0`) |
| pnpm | 12.26.0 |
| Host used for verification | macOS x64 (`darwin-x64`) |

## Compatibility changes

Only API surfaces that changed between 0.2.1 and 0.2.3 were touched.

| File | Change | Why |
| --- | --- | --- |
| `src/app/resources.ts` | `SessionController.inspect(id)` → `SessionController.events({ address, maxMessages }, signal)`, mapping `records` to events | `inspect` was removed in 0.2.2; `events` is the cold-safe history reader |
| `src/app/resources.ts`, `src/app/runtime.ts` | `sessionController.modelCatalog()` → `ctx.modelController.catalog()` | the model catalog moved to the settings controller |
| `src/app/api.ts`, `src/app/http.ts` | `ModelCatalog` imported from `@deepseek-ai/dsh-api-settings-controller` | that package now owns the type |
| `src/app/http.ts` | `ctx.webServer.port ?? 0` | `port` became optional in 0.2.2 |
| `src/client/deployment.tsx` | read-only check uses `snapshot.writable === false` | `ConfigFormSnapshot.mode` was removed |
| `package.json` | all `@deepseek-ai/*` development/peer pins moved to `0.2.3-alpha.4`; `engines.dsh` `^0.2.3-alpha.4`; pnpm 12.26.0 | build against the current host |

Test-harness updates (no product behaviour asserted differently beyond the removed installer):

- `tests/bundle-patch.spec.ts` uses the include plugin's own `parseEntryYaml`, and reads
  `applyEntryPatches(...).data` (the patched rows).
- `tests/tools.spec.ts` / `tests/fixtures/host.ts` provide `events()` and a `modelController` catalog.
- `tests/runtime.spec.ts` supplies the new `AssembledSection.order` and `systemUpdates` fields.
- `tests/role-models.spec.ts` stubs `sessionProjections` (the real registry needs a full Session) and
  retires assertions that depended on the removed `installModelSelection(ctx, host)` host object.
- `tests/panel-deployment.spec.tsx` / `tests/fixtures/panel-server.ts` drop the removed
  `ConfigFormSnapshot.mode`.

## Verification

```
pnpm typecheck   # exit 0
pnpm build       # exit 0
pnpm test        # 59 files, 1197 tests passed
```

Activation on a clean host: a scratch `DSH_HOME`, the built bundle installed with `link:`, and the web
profile booted on `dsh 0.2.3-alpha.4`. The plugin's client module registers, and
`GET /orchestrator/api/state` answers `200` with the runtime initialized (the state reports the
expected `repositoryUnset` setup problem before a Source is configured).

## Install

```sh
dsh plugin --profile <profile> add "git+https://github.com/Fresh-Mint/dsh-superagent-prototype.git"
```

The bundle needs a `stateDir`. Add it to the profile's `cordis.patch.yml`:

```yaml
- id: dsh-superagent
  config:
    stateDir: /absolute/path/for/dsh-superagent
```

Then boot the profile and configure the GitHub Source (repository and `gh` CLI) in the panel.
Delivery defaults to a patch; auto-merge is off.

## End-to-end

Attempted on 7 December 2026 in GitHub mode against a private sandbox repository, using the only
available `gh` identity.

Configuration succeeded: the GitHub Source saved, setup resolved the agent account with no problem,
health read `ready`, and a request issue was filed (00:00:15Z, mentioning the agent).

No Trigger, Eval, Ticket or worker session followed. The evidence shows the filter, not a failure:
notification polling read `0 notifications` (a self-authored issue notifies nobody), the
`github-since` cursor advanced past the issue timestamp, and the repository `/issues` stream read the
issue and advanced its cursor to within 5 seconds of it — then discarded it at the `sameName(item.user.login, login)`
guard in `src/sources/github.ts`, because the requester and the agent account are the same identity.
All engine tables stayed empty and load stayed at `running:0 queued:0`.

Conclusion: a true end-to-end run needs a second GitHub identity for the requester, or a Feishu bot.
The ticket/worker lifecycle remains covered by the in-repo runtime tests, but this fork does not claim
a live end-to-end ticket on the current alpha.

One upstream quirk surfaced during setup: the GitHub Source's strict policy schema accepts
`{id}` but rejects the optional `name` that the generic allowed-sender schema permits. It is unrelated
to the alpha.4 port (`{id}` works).

## Limits

- Research code, not an official DeepSeek product, and not a sandbox: executors run with full OS access.
- Verified on macOS x64 only. Windows and Linux are untested for this port.
- DSH alpha APIs move quickly; re-check this port against each new tag.
- Upstream has issues and pull requests disabled, so this fork carries the port.

## License and credit

MIT. Design and original code © DeepSeek Harness Team (see `LICENSE` and upstream `README`).
