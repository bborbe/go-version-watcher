# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

- chore: update github.com/bborbe/cqrs to v0.6.22, github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/kafka to v1.31.1, github.com/bborbe/log to v1.7.13, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.12.4

- chore: bump github.com/bborbe/agent to v0.159.1 so github.com/bborbe/vault-cli is no longer in go.mod (agent uses github.com/bborbe/vault)

## v0.12.3

- chore: update github.com/bborbe/cqrs to v0.6.20, github.com/bborbe/errors to v1.7.3, github.com/bborbe/http to v1.29.1, github.com/bborbe/kafka to v1.30.6, github.com/bborbe/log to v1.7.12, github.com/bborbe/notification to v0.7.15, github.com/bborbe/run to v1.13.2, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.4

## v0.12.2

- chore: update Go to 1.27.5 and github.com/bborbe/agent to v0.151.0, github.com/bborbe/cqrs to v0.6.19, github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.0, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/log to v1.7.11, github.com/bborbe/notification to v0.7.14, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.12.1

- chore: update github.com/bborbe/agent to v0.150.0, github.com/bborbe/http to v1.28.2, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.12.0

- feat: consume the shared cluster build script instead of a vendored copy — `hack/build-cluster.sh` is gone and `Makefile.docker` fetches `build-cluster.sh` and `build-job.yaml` from `bborbe/coding` into `.build-scripts/` at build time, so a change to the build path is one PR there instead of one PR in every repo. `hack/cluster-alias.sh` stays vendored (the parse-time `BUILD_TARGET` probe sources it) and is copied into the fetch dir, so the probe and the build cannot resolve different aliases. The recipe prints the fetched script's `sha256sum` so a build can be traced to the exact script revision that ran it, and `PUSH` is now a make variable (`PUSH=false make build …`). Task: 81f18fc5-f22f-45b5-8dd3-1d20675bed77

## v0.11.1

- chore: update github.com/IBM/sarama to v1.62.0, github.com/bborbe/agent to v0.149.0, github.com/bborbe/cqrs to v0.6.18, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.1, github.com/bborbe/kafka to v1.30.4, github.com/bborbe/log to v1.7.10, github.com/bborbe/notification to v0.7.13, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2

## v0.11.0

- fix: **a failed task publish now fails the cycle instead of returning `nil`.** The run-once path gates `completeCheckTask` on `Poll`'s error, so returning `nil` on a failed publish closed the check task as done while no update task existed — the release signal was lost silently and nothing was left for a human to see. The failure now returns an error and records a distinct `publish_error` cycle metric, so a build failure (`build_error`) and a publish failure no longer collapse into one label.
- refactor: drop the watcher's unused `notificationPublisher` collaborator. The go-release notification is no longer published from the stateless path (see below), so the field, the constructor parameter and the factory's wiring for it were dead surface.

- fix: **the go-release notification is no longer published from the stateless path.** Removing the cursor made emission unconditional, and the notification has no dedup of its own — the command carries no idempotency key and the notification core keeps no seen-store — so a daily `RUN_ONCE` Job re-announced the same version every run. The task's `recurring:` marker dedupes the task; nothing deduped the notification, and `previous < latest` cannot gate it (on a quiet day the top two stable versions differ permanently, so that guard is true every run). Re-homing it to the task-created consumer, which sees each version exactly once, is a separate change.
- fix: **`Poll` returns errors instead of swallowing them.** It previously logged and returned `nil` on a go.dev failure, so the success gate before `completeCheckTask` could never fail and certified nothing. A failed poll now fails the Job, and the poll loop logs and continues as before.
- fix: **one go.dev fetch, not two, and the `previous < latest` guard is restored.** `GoDevClient.LatestTwoStable` returns both versions from a single request; calling `LatestStable` and `SecondLatestStable` in sequence was two requests whose results could straddle a release. A list whose top two entries are equal no longer emits.
- test: cover `completeCheckTask` (unset `TASK_ID` is a no-op; set sends one command; a sender error is returned) and `LatestTwoStable`/`SecondLatestStable`, including the single-stable-entry error.

- feat: **the poll is stateless — no cursor — and dedup moves to the task controller.** A Kubernetes Job has no PVC, so the old cursor contract made every run a cold start that seeded to the latest version and emitted nothing: the mechanism the daily check depends on could never fire. `Poll` now reads the max stable version and the **second-max** (`GoDevClient.SecondLatestStable`, new) and emits for the latest on every run, taking `previous_version` and `release_kind` from the upstream list instead of a stored cursor. Idempotency is the emitted task's `recurring:` marker: `agent-task-controller` holds a terminal recurring instance in its slot (`isRecurringTaskCommand` → `ReopenTerminal: false`) rather than re-materializing it, so a completed update task is never re-filed. The emitted frontmatter gains `recurring: go-version:<version>`. `LoadCursor`/`SaveCursor` and the cursor-admin HTTP endpoints remain for now; the poll no longer uses them, and the `cursorPath`/`seedVersion` watcher fields are retained so the constructor signature and the still-running StatefulSet are unchanged.
- feat: **a run-once Job now completes its own check task.** A succeeded Job that leaves its task open is suppressed and then parked at `human_review`, so without this the daily check never reaches a terminal state and one non-terminal row accumulates per day. `main.go` gains a `TASK_ID` field (the executor passes the task's identifier in that env var, `agent-task-executor` `pkg/spawner/job_spawner.go:757`); when set, a successful `RUN_ONCE` cycle publishes a `task.CompleteCommand` through the new `factory.CreateKafkaCompleteSender` before exiting. Unset `TASK_ID` is a no-op, so the long-running mode and any Job started outside the executor are unaffected.

## v0.10.0

- feat: add a `RUN_ONCE` env flag that runs one poll cycle and exits, so a Kubernetes Job can reuse this image. `AgentConfiguration` carries no `command`/`args`, so an env-driven mode is the only way to select the one-shot path without forking the image.

## v0.9.4

- chore: remove orphaned section comments left in `.trivyignore` by the stale-ignore sweep

## v0.9.3

- chore: remove 24 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)
- chore: install Trivy from a pinned release tarball in CI so the job no longer depends on the retired apt-key helper

## v0.9.2

- chore: update Go to 1.27.4 and github.com/bborbe/agent to v0.141.0, github.com/bborbe/cqrs to v0.6.16, github.com/bborbe/http to v1.26.34, github.com/bborbe/kafka to v1.29.14, github.com/bborbe/log to v1.7.9, github.com/bborbe/notification to v0.7.12, github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3

## v0.9.1

- chore: update github.com/bborbe/agent to v0.139.7, github.com/bborbe/http to v1.26.33, github.com/bborbe/kafka to v1.29.13, github.com/bborbe/log to v1.7.8, github.com/bborbe/notification to v0.7.11

## v0.9.0

- feat: Add the cluster build runner files (`hack/build-cluster.sh`, `hack/cluster-alias.sh`, `hack/build-job.yaml`, `hack/build-cluster-bootstrap.sh`, `hack/dockerconfig.json.tpl`) and switch the Dockerfile to module mode so a fresh clone with no `vendor/` builds the image
- feat: Add a `BUILD_TARGET` dispatch to `Makefile.docker` — `make build` stays local while `make build BUILD_TARGET=<cluster> REF=<sha> VERSION=<tag>` builds inside the cluster — and document both arms, the Docker Hub push constraint and the nuke `MIRROR_IMAGES` coupling in the README

## v0.8.8

- chore(dark-factory): worktree workflow with PR delivery

## v0.8.7

- chore: restate the do-not-merge contract in the gate workflow

## v0.8.6

- chore: update github.com/bborbe/agent to v0.138.0, github.com/bborbe/cqrs to v0.6.15, github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/log to v1.7.6, github.com/bborbe/notification to v0.7.10, github.com/bborbe/run to v1.11.10, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.8.5

- chore: update github.com/bborbe/agent to v0.112.0, github.com/bborbe/kafka to v1.28.4, github.com/bborbe/notification to v0.7.3, github.com/bborbe/sentry to v1.10.5

## v0.8.4

- chore: update Go to 1.27.3 and github.com/bborbe/agent to v0.103.1, github.com/bborbe/kafka to v1.28.3, github.com/bborbe/service to v1.11.0

## v0.8.3

- chore: update github.com/bborbe/agent to v0.101.0, github.com/bborbe/http to v1.26.30

## v0.8.2

- chore: update Go to 1.27.2 and github.com/IBM/sarama to v1.61.1, github.com/bborbe/agent to v0.100.0, github.com/bborbe/cqrs to v0.6.12, github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.29, github.com/bborbe/kafka to v1.27.1, github.com/bborbe/log to v1.7.4, github.com/bborbe/notification to v0.7.2, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.16, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v0.8.1

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.8.0

- feat: publish a `NotificationPublishCommand` (type `go-release`) alongside the go-version update task, so new stable Go releases land in Discord via the generic notification core

## v0.7.2

- chore: update Go to 1.27.1 and github.com/bborbe/agent to v0.87.4, github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/kafka to v1.25.15, github.com/bborbe/service to v1.10.13

## v0.7.1

- fix: `make build` refuses to stamp a version onto a tree that is not that version's tag (`check-version-tag`, escape hatch `ALLOW_UNTAGGED_BUILD=1`). `VERSION` defaults to the newest tag repo-wide, so an operator-run build from an untagged or older tree silently republishes under the newest tag. The guard compares `git describe --exact-match HEAD` against `$(VERSION)` and exits non-zero on mismatch.

## v0.7.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.6.3

- chore: update github.com/bborbe/agent to v0.83.1, github.com/bborbe/errors to v1.5.21, github.com/bborbe/log to v1.6.25

## v0.6.2

- chore: update Go to 1.27.0 and github.com/IBM/sarama to v1.60.2, github.com/bborbe/agent to v0.83.0, github.com/bborbe/cqrs to v0.6.8, github.com/bborbe/errors to v1.5.20, github.com/bborbe/http to v1.26.24, github.com/bborbe/kafka to v1.25.9, github.com/bborbe/log to v1.6.24, github.com/bborbe/run to v1.9.37, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/service to v1.10.9

## v0.6.1

- chore: Bump errcheck to v1.20.0 and golangci-lint to v2.13.1 for Go 1.27 support

## v0.6.0

- feat: gate task emission on docker.io having published the golang image for the new Go version — go.dev lists a release up to a day before the image exists, so the watcher now checks the Docker Hub manifest before emitting and holds the cursor (`image_not_ready`) until the image is available.

## v0.5.3

- update Go to 1.26.6 and update dependencies, fixing GO-2026-5841, GO-2026-5970, GO-2026-6179, GO-2026-6180

## v0.5.2

- Move the built-in default title/body templates into a dedicated `pkg/tasktemplate` package that `//go:embed`s `default-title.md` + `default-body.md` (mirrors `agent-claude/pkg/prompts`). Defaults are now authored as markdown files instead of inline Go string literals; no behavior change.

## v0.5.1

- Make the built-in default task body deployment-agnostic — drop the vault-specific `[[Go - Update Version]]` runbook reference and "bborbe Go repos" wording so the watcher is reusable as-is by anyone. Deployment-specific content (e.g. a runbook link) now comes from `TASK_BODY_TEMPLATE`.

## v0.5.0

- Add `TASK_TITLE_TEMPLATE` and `TASK_BODY_TEMPLATE` envs — Go text/template overrides for the emitted task's title and body (fields: Version, Number, ReleaseKind, PreviousVersion, ReleaseNotesURL, DownloadsURL); empty = built-in bborbe defaults. Lets Quant and Octopus deployments customize task content.

## v0.4.0

- Add `TARGET_VAULT` env (standard task-routing param alongside `TASK_ASSIGNEE`/`TASK_STATUS`/`TASK_PHASE`/`TASK_SUFFIX`): sets the emitted `CreateCommand.TargetVault` (via the sender's default-vault) so the task-controller materializes the task into the named Obsidian vault (e.g. `personal` → `24 Tasks/`). Empty = controller default (openclaw).

## v0.3.0

- Add `SEED_VERSION` env (cold-start seeds a lower version so the first poll
  emits a task for the current latest) and cursor admin endpoints
  `/resetcursor`, `/setcursor/{version}`, `/trigger` (force an immediate poll)
  for operational reset / live end-to-end testing.

## v0.2.0

- Emitted-task assignee/status/phase and an optional title suffix are now
  env-configurable (`TASK_ASSIGNEE`/`TASK_STATUS`/`TASK_PHASE`/`TASK_SUFFIX`),
  defaulting to human/in_progress/todo/none. Enables distinct routing per
  deployment (quant vs octopus).

## v0.1.0

- Initial release. Polls `https://go.dev/dl/?mode=json` on an interval, computes the
  max `stable:true` Go version, and emits one deduplicated `CreateTaskCommand`
  (`task_type: go-version-update`, `assignee: human`) per new version pointing at
  the Go update runbook. Persists a single-value cursor (`LastSeenVersion`) at
  `/data/cursor.json`. Builds and publishes
  `docker.io/bborbe/go-version-watcher:<version>` via `make buca`.
