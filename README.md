# timhall dotfiles

Your dotfiles are how you personalize your system. These are mine, machine configuration managed with [chezmoi](https://chezmoi.io). Previously a [holman](https://github.com/holman/dotfiles)-style repo with a `script/bootstrap` symlinker.

## Requirements

Xcode Command Line Tools. It opens a GUI dialog, so it can't be scripted:

```sh
xcode-select --install
```

Everything else, including Homebrew, is installed by `chezmoi apply`.

## New machine

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin init --apply timhall
```

That installs chezmoi to `~/.local/bin`, clones this repo to
`~/.local/share/chezmoi`, runs the provisioning scripts, and writes `$HOME`.
There is nothing to install first: `brew install chezmoi` would be circular,
since chezmoi is what installs Homebrew.

The `-b ~/.local/bin` matters. Without it the installer drops the binary in
`./bin` of whatever directory you ran it from and prints `add bin to your PATH
to use chezmoi`. That message is informational, not an error: the install and
`init --apply` still run, but a bare `chezmoi` won't resolve afterwards.
`~/.local/bin` is already on `PATH` via `.zshenv`, so once the apply finishes,
open a new shell (or `exec zsh`) and `chezmoi` works. Until then, call it as
`~/.local/bin/chezmoi`. Homebrew later installs its own copy from the
`Brewfile`; the `~/.local/bin` one is harmless and can stay.

To look before it writes, drop `--apply`, then run `chezmoi diff` and
`chezmoi apply -v` separately.

If you already ran the installer without `-b`, the binary is in `./bin`. Run
`./bin/chezmoi init --apply timhall` (or `apply -v` if init already completed),
then delete the stray `bin/` directory.

## Few templates

Templates are a last resort. `chezmoi re-add`, the one command that pulls a
live edit back into the repo, refuses to touch them, so every templated file
leaves that fast path and drifts instead.

Where something genuinely has to vary, use the tool's own local-override
mechanism rather than a chezmoi template: git `[include]` and
`includeIf gitdir:`, zsh `source`, `CLAUDE.md` `@import`. Routing by directory
beats routing by machine, because it is identical everywhere.

A file earns template status only when a value truly differs between machines.
A path appearing in it is not enough.

Two files qualify. The package script templates only the Brewfile digests that
tell chezmoi when to re-run it. `~/.claude/settings.json` adds work-only
sandbox paths, because `settings.local.json` is unsynced scratch. Both gate on
the marker file `~/.config/dotfiles-work`, which keeps the difference out of
chezmoi's data entirely.

To pull a live edit to `~/.claude/settings.json` back, `re-add` won't work:
copy the change into `dot_claude/private_settings.json.tmpl` by hand, keeping
the `{{ if stat ... }}` block intact.

## Day-to-day

| Task                                                    | Command                                                 |
| ------------------------------------------------------- | ------------------------------------------------------- |
| Preview pending changes                                 | `chezmoi diff`                                          |
| Apply source -> `$HOME`                                 | `chezmoi apply -v`                                      |
| Edit a managed file (edits source, then apply)          | `chezmoi edit ~/.claude/settings.json && chezmoi apply` |
| Pull an ad-hoc edit from a live file back into the repo | `chezmoi re-add` (auto-commits)                         |
| Start managing a new file                               | `chezmoi add ~/.somefile`                               |
| Make a file a template                                  | `chezmoi chattr +template ~/.somefile`                  |

The source lives at `~/.local/share/chezmoi`, chezmoi's default. A symlink at
`~/dev/timhall/dotfiles` points to it, so it sits alongside everything else in
`~/dev` for editing: same directory, two paths. It is a normal git repo; commit
and push as usual, or use `chezmoi git -- <args>` / `chezmoi cd`.

## Syncing live edits back

Tools and installers edit live files (`~/.zshrc`, `~/.gitconfig`) without
telling the repo. To find and capture those edits:

1. `chezmoi status`. An `M` in the first column means the live file changed
   since chezmoi last wrote it; `MM` also means it differs from the source.
2. `chezmoi diff --reverse` shows what `re-add` would pull in (live -> source).
   Plain `chezmoi diff` is the opposite direction: what `apply` would overwrite.
3. `chezmoi re-add <files>`, naming only the ones you want. It commits
   automatically.
4. `chezmoi git -- push`. Pushing is never automatic.

When an installer appends to `.zshrc` (PATH lines, completions), move the line
to `.zshenv`, then `chezmoi apply ~/.zshenv ~/.zshrc` to clear it from the live
file. Otherwise `status` keeps flagging it.

## What's here

- **shell**: `.zshenv` (PATH and toolchain), `.zshrc` (aliases and shell
  integration), `.zshenv.local` (secrets, seeded once; see below).
- **git**: `.gitconfig`, `.gitconfig.aliases`, `.gitignore`.
- **ssh**: `.ssh/config`.
- **`dot_claude/`** -> `~/.claude/`: Claude Code global config. `CLAUDE.md` and
  `settings.json` (curated permission allowlist).
- **`.config/zed/`**: `settings.json` and `keymap.json`.
- **`.npmrc`**, **`.yarnrc.yml`**: read `${NPM_TOKEN}` from the environment
  rather than storing a token, so npm, pnpm, and yarn share one value and the
  repo stays clean. Yarn 2+ ignores `.npmrc`, hence the second file.
- **`Brewfile`**, **`Brewfile.work`**, and four `run_` scripts: install
  Homebrew, reconcile packages, bootstrap toolchains (rust via rustup, node via
  fnm, python via pyenv), and set macOS defaults.
- **`.config/chezmoi/chezmoi.toml`**: chezmoi's own settings. `re-add` stages
  and commits automatically so a rescued edit cannot sit uncommitted; pushing
  stays manual.

## After a fresh install

What `chezmoi apply` can't do, in dependency order. Everything here either
needs a browser, a password, or a GUI toggle no script can reach.

- [ ] **On a work machine, `touch ~/.config/dotfiles-work` and re-run
      `chezmoi apply`.** That marker is the only thing distinguishing the two
      machine types; it gates `Brewfile.work` (1Password, Docker,
      CircleCI, aws-vault, and the Docker sandbox tap). Do it before the token
      step below if you keep those tokens in 1Password.
- [ ] **Fill in `~/.zshenv.local`** with `CIRCLECI_TOKEN` and `NPM_TOKEN`.
      Wherever you keep them (1Password, Apple Passwords, or freshly
      minted) is a per-machine decision. The file ships with placeholders, and chezmoi
      creates it only when absent and never overwrites it, so real values are
      safe there. `~/.npmrc` and `~/.yarnrc.yml` resolve `${NPM_TOKEN}`, so anything touching a
      private package fails until this is done; public installs work regardless.
- [ ] **`gh auth login`.** GitHub credentials are generated per machine rather
      than carried in the repo.
- [ ] **Generate an SSH key and add it to GitHub**, if you want SSH remotes:
      `ssh-keygen -t ed25519`, then `gh ssh-key add ~/.ssh/id_ed25519.pub`.
      Nothing in this repo creates one. `~/.ssh/config` deliberately does not
      name a key, because ssh already tries `id_ed25519` by default and skips
      it silently when absent.
- [ ] **Clone the repos on `PATH`.** `.zshenv` adds `~/dev/scripts/bin`,
      `~/dev/timhall/skills/bin`,
      `~/dev/scratch/project-guide/packages/cli/dist`, and
      `~/dev/postman-eng/unified-runtime-monorepo/scripts`. Missing entries are
      harmless, but the tools aren't there until you clone them.
- [ ] **Install agent skills.** They are deliberately not in this repo; see
      Related below. `npx skills add` prompts for which skills to take from
      each repository, so this restores a chosen subset rather than everything:

      ```sh
      npx skills add timhall/skills        # hello, work, tracker, pair-programming
      npx skills add mattpocock/skills
      npx skills add vercel-labs/skills    # find-skills
      npx skills add AminBlg/SimpleEnglish
      ```

      Skills land in `~/.agents/skills` and are linked into `~/.claude/skills`.
      Note that `~/.agents/.skill-lock.json` tracks only third-party skills and
      drifts from what is actually installed, so the list above is the reference,
      not that file.
- [ ] **Safari -> Settings -> Advanced -> "Show full website address".** Safari's
      preferences sit in a TCC-protected container, so `defaults write` cannot
      reach them without granting the terminal Full Disk Access. That grant
      would give every script you run access to Mail, Messages, and every app
      container on the machine, which is not a fair trade for one checkbox.
- [ ] **Sign in to the rest**: Chrome, Docker Desktop, and on a work machine
      Slack and Postman.
- [ ] **Log out and back in** so dark mode and the login-time defaults apply.

## Optional: local edit predictions

Zed's edit predictions use Zed's hosted provider by default. This machine
points them at a local model instead, which needs setup that no script does:
install LM Studio, download `sweep-next-edit-1.5b-mlx`, start its server on
port 1235, then replace the `edit_predictions` block in
`~/.config/zed/settings.json`:

```json
"edit_predictions": {
  "open_ai_compatible_api": {
    "max_output_tokens": 512,
    "prompt_format": "sweep",
    "model": "sweep-next-edit-1.5b-mlx",
    "api_url": "http://localhost:1235/v1/completions"
  },
  "provider": "open_ai_compatible_api",
  "mode": "subtle"
}
```

The repo deliberately keeps the hosted provider, so `chezmoi apply` overwrites
this block. Re-paste it afterward, or apply by target and skip the Zed file.

## What's _not_ synced

No secrets in any form, not even encrypted. The repo is public, so ciphertext
in it would be a permanent bet on the cipher and the key. Credentials are either
generated per machine by their own tool (`gh auth login`) or typed once into
`~/.zshenv.local`, which is sourced from `.zshenv` so every shell sees them,
including the non-login shells that agents spawn.

`~/.claude/settings.local.json` is machine-local scratch, auto-filled by
"always allow" prompts, and is chezmoi-ignored on purpose (see
`.chezmoiignore`). Durable, portable grants belong in `settings.json`.

Shell history, Zed's caches, and similar state are ignored too.

## Related

Agent _capabilities_ (skills and the `track` CLI) live in
[timhall/skills](https://github.com/timhall/skills), installed separately via
`npx skills add`. This repo carries the _config_; that repo carries the
_behavior_. Seed `~/.claude/CLAUDE.md` from its `system-instructions.md`.

Keeping skills out of here is deliberate. Most installed skills come from
third-party repositories, vendoring them would mean owning content this repo
did not author, and the restore path (`skills experimental_install`) reads a
project-scoped `skills-lock.json` rather than the global lock file. The
checklist above documents the four sources instead.
