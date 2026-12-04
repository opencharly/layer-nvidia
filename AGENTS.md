# AGENTS.md — layer-nvidia

Standalone candy repo for the `nvidia` layer — NVIDIA GPU runtime support. The
candy lives in `charly.yml` at the repo root: multi-distro package arms, the
`LD_LIBRARY_PATH` environment, the Vulkan ICD wiring and signature-verification
`plan:` steps, and the embedded `skill:` entity projected into the marketplace
corpus as `/charly-distros:nvidia`.

Canonical files:

- `charly.yml` — the `nvidia:` candy entity and the `nvidia-skill:` skill entity.
- History: `git log` (one squash commit per PR, at its CalVer tag); read it before
  changing baked checks.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-distros:nvidia` — the owning skill. GPU runtime, CDI device
  generation, the distro package arms, and verification. Load before editing or
  troubleshooting the layer.
- `/charly-image:layer` — the candy authoring reference (`charly.yml` schema,
  `plan:` step verbs incl. `check:`, per-distro `distro:` arms, package/repo
  sections, and service declarations). Load before editing any entity field or
  plan step.

## Build / validate / test

- `charly box validate` at the repo root — the structural check: the manifest
  must parse and validate at the installed charly.
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has no
  per-repo candy gate.
- The candy's `plan:` `check:` steps are the functional evidence; they must stay
  valid on every distro arm they run on. A `check:` step may declare
  `exclude_distro:`: the check runner honours it (`RunOne` in
  `sdk/kit/planrun.go`) and skips the step when any of the IMAGE's distro TAGS
  intersects the list; the box and live gathers seed those tags from the image
  metadata. It filters on distro tags, never on TOOLING — so when the reason a
  check cannot hold is the tool (there is no DNF here), scope the guard in the
  command, as `nvidia-container-toolkit-gpgcheck-enforced` does. The BUILD
  emitter does not read the field: a `run:` install step's `exclude_distro:` is
  inert at image-build time.

## Modify this repo

- Edit the `nvidia:` candy entity AND the `nvidia-skill:` skill entity in
  `charly.yml` together. The skill is the projected usage source, so a package,
  distro-arm, or behaviour change that is not mirrored in the skill leaves the
  corpus stale.
- Package changes go in the top-level `package:` or a `distro:` arm; repository
  and signing policy go in the matching `distro:` arm's `repo:` block.
- New behaviour claims belong in the `plan:` as an observable `check:` step, and
  in the skill body. Keep the Fedora signature-verification check intact.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
