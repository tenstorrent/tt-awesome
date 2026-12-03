# Contributing to Awesome Tenstorrent

Thank you for helping build the definitive resource for the Tenstorrent ecosystem!

## Adding an entry

### Option A: Submit via issue (no PR required) — recommended for most contributors

[Open a submission issue →](https://github.com/tenstorrent/tt-awesome/issues/new?template=submit-entry.yml)

Fill in the form fields (name, description, affiliation, links, categories, etc.). A maintainer will review your submission. Once the `approved` label is applied, a pull request is created **automatically** — you don't need to fork the repo or write any JSON.

### Option B: Interactive CLI

```bash
python3 scripts/add_entry.py
```

The CLI prompts for every required field, offers multi-select for categories and hardware, validates inline, and writes the `.json` file to the right `entries/{category}/` subdirectory. It prints the git commands to open a PR when done.

### Option C: Write the JSON directly

1. Create `entries/{primary-category}/your-entry-id.json`
2. Fill in the schema (see below)
3. Run `python3 scripts/validate.py` to check it
4. Optionally preview: `python3 scripts/generate_readme.py`
5. Open a pull request

## JSON schema

Every entry must be valid against this schema:

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | Kebab-case; must match filename stem |
| `name` | string | yes | Display name |
| `description` | string | yes | 1–3 sentences, plain text |
| `affiliation` | enum | yes | `community` · `affiliated` · `official` |
| `categories` | string[] | yes | At least one; first entry determines subdirectory |
| `tags` | string[] | no | Freeform, lowercase, hyphenated |
| `links` | object[] | yes | At least one; first `repo` link is canonical |
| `links[].type` | enum | yes | `repo` · `article` · `talk` · `video` · `website` · `demo` · `lesson` · `paper` |
| `links[].url` | string | yes | HTTPS URL |
| `links[].label` | string | no | Human label; defaults to type |
| `hardware` | string[] | no | `grayskull` · `wormhole` · `blackhole` · `quietbox` · `galaxy` · `ttsim` · `ascalon` · `atlantis` · `risc-v` |
| `featured` | boolean | no | Elevates entry within its affiliation tier; use sparingly |
| `hidden` | boolean | no | Set `true` to suppress from README and website while keeping the entry in the database |
| `author` | string | no | GitHub username or "Firstname Lastname" |
| `language` | string | no | Primary language |
| `license` | string | no | SPDX identifier |
| `packages` | object[] | no | Published packages — see below |
| `previous_ids` | string[] | no | Retired ids this entry was published under; each gets a redirect page at `entry/<old-id>/` |
| `previous_repos` | string[] | no | `owner/name` pairs the repo used to live at. Written by the nightly job when GitHub reports a rename; keeps old releases from being re-announced |

### Packages

If the project is installable from a package registry, list it in `packages` so the
entry renders an install badge. Each object takes a `type`, a `name`, and any
registry-specific field:

| `type` | Install shown | Registry-specific field | Link built |
|---|---|---|---|
| `pypi` | `pip install <name>` | — | `pypi.org/project/<name>/` |
| `cargo` | `cargo add <name>` | — | `crates.io/crates/<name>` |
| `conda` | `conda install -c <channel> <name>` | `channel` (optional, defaults to `conda-forge`) | `anaconda.org/<channel>/<name>` |
| `apt` | `apt install <name>` | `ppa` or `url` (a PPA is required to install) | Launchpad, or the `url` as given |
| `tt-model` | `tt serve <name>` | — (`name` is the bundle's Hugging Face repo id, `namespace/bundle`) | `huggingface.co/<name>` |

The conda command is rendered with `-c <channel>` on purpose: the packages we link
live on conda-forge rather than in conda's `defaults` channel, so a bare
`conda install <name>` fails for anyone on a stock Anaconda setup.

Do not list a package you have not confirmed is actually published — the badge is an
install promise.

A `tt-model` package is a model bundle published with
[tt-model-manager](https://github.com/tenstorrent/tt-model-manager) and run through
[tt-cli](https://github.com/tenstorrent/tt-cli): `tt serve <namespace>/<bundle>` pulls it
if needed and starts its OpenAI-compatible server. **List only bundles in the community
catalog** — ones whose Hugging Face repo carries the `tt-model-catalog` tag, added by
`tt-model publish`. A listing means the author opted in and the bundle passed tt-model's
card check (published performance and limitations). Check before adding:

```bash
curl -s https://huggingface.co/api/models/<namespace>/<bundle> | python3 -c \
  "import json,sys; print('tt-model-catalog' in json.load(sys.stdin)['tags'])"
```

A pushed-but-unlisted bundle, or one in an older format that `tt serve` refuses, does not
qualify.

## Affiliation policy

| Value | Who qualifies |
|---|---|
| `community` | Anyone not employed by Tenstorrent |
| `affiliated` | Tenstorrent employees contributing in a personal capacity (e.g. personal GitHub repos, not under a Tenstorrent-owned org) |
| `official` | Repositories in any Tenstorrent-owned GitHub org |

### Tenstorrent-owned orgs

`official` is not limited to the `tenstorrent` org. Tenstorrent publishes code from
several orgs, and a repo in any of them qualifies:

| Org | What lives there |
|---|---|
| [`tenstorrent`](https://github.com/tenstorrent) | The main org — tt-metal, tt-forge, tt-kmd, and most of the stack |
| [`tenstorrent-riscv-software`](https://github.com/tenstorrent-riscv-software) | RISC-V software work, e.g. `tt-bh-linux` |
| [`tenstorrent-metal`](https://github.com/tenstorrent-metal) | Older Metal-era repos |
| [`tenstorrent-forks`](https://github.com/tenstorrent-forks) | Tenstorrent's public forks of upstream projects |

If you hit a Tenstorrent-owned org that isn't listed here, it still counts as
`official` — please add it to this table in the same PR, **and** to
`TENSTORRENT_ORGS` in `scripts/validate.py`.

`validate.py` cross-checks the two directions of this rule against your entry's
first `repo` link, so a mislabeled affiliation fails CI:

- repo in a Tenstorrent-owned org but affiliation isn't `official` → error
- affiliation is `official` but the repo owner isn't a known Tenstorrent org → error

Entries with no `repo` link, or whose repo is hosted somewhere other than GitHub,
are skipped rather than guessed at.

**Community entries are shown first** in every category. This is intentional — the goal is to surface what the community has built, not to be an index of official repos.

## Category slugs

| Slug | Label |
|---|---|
| `getting-started` | 🚀 Getting Started |
| `ai-models` | 🤖 AI & Models |
| `agents` | 🕵️ AI Agents |
| `kernels` | ⚙️ Custom Kernels & Low-Level |
| `compilers` | 🔨 Compilers & Frontends |
| `dev-tools` | 🛠 Dev Tools & Debugging |
| `hw-system` | 🖥 Hardware & System |
| `cloud-infra` | ☁️ Cloud & Orchestration |
| `riscv-arch` | 🔩 RISC-V & Architecture |
| `research` | 🔬 Research & Papers |
| `games-demos` | 🎮 Games & Demos |
| `media` | 🎨 Media: Image, Video & Audio |
| `guides` | 📚 Guides, Tutorials & Education |
| `blogs` | ✍️ Blogs |

## CI validation

Every pull request touching `entries/` runs `scripts/validate.py` automatically. The PR will not merge if validation fails.

Maintainers: the scheduled workflows, the summarization backend and its secrets, and how to debug a failed nightly run are documented in [`.github/CI.md`](.github/CI.md).

## Star counts

`stars` and `updatedAt` are not in the entry JSON. They are fetched nightly by a GitHub Action and stored in `src/_data/github_meta.json`. Do not add them to your entry file.

## README.md

`README.md` is auto-generated from the entries. Do not edit it by hand — changes will be overwritten on the next deploy.
