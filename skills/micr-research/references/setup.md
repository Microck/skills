# Setup

Use this guide when the user asks to set up micr-research, accepts the setup notice, or accepts an offer to install one missing tool. You do the work. The user should only have to say yes once, sign in where an account is needed, and paste a key when a tool asks for one.

## 1. Read the report

From the skill directory:

```sh
python3 scripts/configure.py
```

It prints JSON and changes nothing. `areas` lists what research can do, each with:

- `status`: `ready`, `verify` (installed, but sign-in unknown) or `missing`
- `skipped`: the user declined this area in an earlier setup
- `without`: what research loses while the area is missing
- `tools`: alternatives for the area. Any one usable tool makes the area ready, except `transcription`, which needs all three parts.

Each tool lists `installed`, `signed_in` (`true`, or `null` when unknown), `install` (for this platform), `account` (null when none is needed), `env`, `verify` and `signup`. `prerequisites` lists npm, uv and go, which several installs need.

If the user asked about one area, work on that area only.

## 2. Make one plan and ask once

Build the whole plan before asking anything:

1. **Installs that need no account.** For each missing area, pick the first tool whose `account` is null, else the first tool. Add any prerequisite its install command needs. Web search and page reading work with Keenable and Scrapling alone, so a user with no accounts still gets a working setup.
2. **Sign-ins.** Areas that need an account to work at all (GitHub, visual video), plus optional accounts that add coverage, such as a second search provider. List optional accounts as optional.
3. **Downloads.** For local transcription, run `python3 scripts/rankings.py transcribe` and name the top model that fits, with its size.

Show the plan in one short message: what you'll install, what needs the user to sign in, and the download size. Ask one question: go ahead with all of it, part of it, or skip setup. If your host has a multiple-choice question tool, use it so the user can pick areas. Don't re-ask for each step once they agree.

Don't skip areas or accounts on the user's behalf because they cost money. Name the tool and let the user decide.

## 3. Install

Run the approved install commands yourself, in parallel when they don't share a package manager. Install prerequisites first. When an `install` value starts with `see`, open that page, find the official command for this platform and run it.

Some installers put tools in `~/.local/bin` or `~/.cargo/bin` and add those folders to PATH only for new shells. Prefix later commands in this session with `export PATH="$HOME/.local/bin:$HOME/.cargo/bin:$PATH";` so the checks below can find them.

When a command needs `sudo` and `sudo -n true` fails, ask the user for their password through your host's secret prompt if it has one. Otherwise give them the one command to run, and continue with the rest.

For transcription, run the `runtime:` line and the chosen model's `install:` line, then save the model:

```sh
python3 scripts/rankings.py transcribe --default MODEL
```

## 4. Sign in

Run each approved `account` command yourself:

- **Browser sign-in** (`firecrawl login`, `tvly login`, `octen login`, `parallel-cli login`, `gh auth login`, `keenable login`): start it, give the user the URL or device code it prints, and wait for it to finish. Prefer the browser flow when the tool offers one.
- **API key**: open the `signup` page for the user, then ask them to paste the key. Use your host's secret prompt when it has one, so the key stays out of the chat. Pass it to the tool's own command (for example `bx config set-key`, or `firecrawl login --api-key`) without echoing it.
- **Key in an environment variable only** (`env` set and no command that stores it): ask where the user keeps secrets. With their consent, add `export NAME=...` to their shell profile, or use their secret manager.

Never write a key to `~/.config/micr-research/config.json`, a log or the reply. If a sign-in fails, report the tool's error and move on to the next one.

## 5. Check and save

1. Run the `verify` command of every tool you installed or signed in to, and read the result. A tool that is installed but fails to run is not ready.
2. Run `python3 scripts/configure.py` again, with the PATH prefix above, and take the final status of each area from this run and step 1, not from memory.
3. Record the outcome so the setup notice stops:

```sh
python3 scripts/configure.py save --skip AREA,AREA
```

List the areas the user declined after `--skip`, or omit it.

4. Reply with a table of areas and their final status. Name anything that failed and the one command or step that would fix it. If PATH changed, tell the user to start a new agent session so research can find the new tools.

## Missing tool during a task

When a task needed a tool from a `missing` area, finish the task with what you have. Then offer once, in one sentence, to set up that area, and follow this guide for that area only if the user agrees. Don't offer again for an area the user skipped.
