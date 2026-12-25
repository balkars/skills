---
name: topdown
description: Draw any codebase top-down as an interactive 3D page you can zoom into, from the whole system down to the code of one function. Services are buildings, modules are floors, files are rooms, functions are screens, load balancers are gates and databases are round tanks. It lights up user journeys and request paths, and draws a clean, flat wiring diagram from Docker Compose, Kubernetes, Kustomize, Helm, Terraform or CloudFormation files, with tasks, pods, CPUs, load balancers and what connects to what. Use it whenever someone wants to see, map, visualize, explore, onboard to or explain a codebase or system, asks "what's what", how a request or feature flows, where the load balancers or resources are, how services are connected or deployed, what a branch or pull request changes in the system, or says topdown, top-down view, system map, 3D view or architecture view, even if they don't ask for 3D. Runs locally and makes one offline HTML file.
license: MIT. LICENSE.txt has the full text
compatibility: Needs Python 3.9 or newer and a way to run commands and read files. Nothing to install and no network access. git is optional, for comparing branches.
metadata:
  version: "1.0.0"
---

# Topdown

Turn a repo into one HTML page: a city at night that people zoom into. The scripts read the code. Your job is the part a script can't do: deciding what the main parts are, naming them in plain words, and writing the journeys people take through the system.

**Everything stays on the machine.** The scripts use only Python's standard library and make no network calls. The page loads nothing, and a security policy inside it stops it from ever contacting an address. Keep it that way: don't upload, publish or paste the page anywhere unless the person asks, because it contains their source code.

**Secrets.** The builder blanks passwords, keys, tokens, emails, IP addresses, internal hostnames and home folders. It also reads `.env` and similar files, in memory only, to check that none of their real values are in the page, and refuses to write the page if one is. Never open those files yourself, never print a value from them, and never put one in the plan: write "Redis", not its address.

## Steps

Below, `SKILL` is the folder this file is in and `REPO` is the codebase. Use full paths for both, in quotes if they contain spaces. Everything is written to `REPO/.topdown/`, which ignores itself in git. Python 3.9 or newer is enough, with nothing to install; on Windows the command is usually `python` or `py` instead of `python3`.

### 1. Scan

```bash
python3 SKILL/scripts/topdown.py scan REPO
```

This writes a first draft, `REPO/.topdown/plan.json`, and prints what it found. When the repo says how it is deployed, the draft follows that: one building for each thing that runs, named after it, and the folders nobody deploys in a district called "Other code". It also prints: folders, ways in (routes, pages, commands), deployment facts with file and line, database tables, and a draft list of parts and links. If a plan already exists it is left alone and the new draft goes to `plan.draft.json`. `--max 200` prints longer lists. A very large repo can take a minute or two.

If REPO holds several unrelated projects, ask which one to draw. If it is clear, don't ask anything; just start.

### 2. Improve the plan

Read the README, the entry points and the deployment files, then edit `plan.json`. The draft is mechanical and will be partly wrong. [references/plan.md](references/plan.md) has every field and an example; read it before editing.

What matters, in order:

1. **Parts (aim for 8 to 25).** A part is something a developer on this team would draw as a box.
   - Several deployables: one building each.
   - One app: its main areas (billing, search, auth), not generic layers like `utils` or `lib`. Merge small helpers into the part that uses them, or one part called "Shared code".
   - A library or command-line tool: its main modules.
   - Add databases, queues, outside APIs and load balancers that are really there. Drop dependencies that hardly matter.
   - Give each a plain `name` and a one-sentence `role` that a new joiner would understand.
2. **Links.** Keep the calls that explain the system. The draft follows imports and types, but not every call can be followed, so check surprising ones in the code. Drop noise such as everything calling a logger.
3. **Machines (`run`).** Only numbers that are written in the repo, each with `from` set to the file and line. If a number isn't there, leave `run` out: the page then says "Not found in the code", which is useful and true. Never estimate CPUs or copies. If one file overrides another (a production overlay), use the production value and say so in `notes`. With an autoscaler, set `copies` to its minimum, `max` to its maximum and `scale` to its file and line. Numbers from test, example or optional folders are weaker: say so in `notes`.
4. **Journeys (aim for 5 to 10).** What people actually do, named the way a user would say it: "Pay for an order", not "POST /checkout". Pick the ones that matter most, and together let them cover most of the parts. Use commands for a CLI and main calls for a library.

5. **Wiring.** The scan's `## Wiring` section is read straight from Compose, Kubernetes, Kustomize, Helm, Terraform and CloudFormation files: what runs, how many copies, how many CPUs each, and which file and line connects it to what. It also finds the file each box starts in, from its start command, its Dockerfile, `package.json` or supervisor config. That is the link between the two views: a box opens the room it starts in, and the room opens the box. It is rebuilt from those files on every build, so leave it alone unless something is missing or wrong. Then add a `wiring` block to the plan (`references/plan.md` shows it):
   - The deployment is written in something it can't read, such as CDK or Pulumi: read those files yourself and list the boxes and wires in `add`, each with its file and line.
   - A shared config names many services, so the scan says it couldn't tell which one uses which: check the code and add the real wires.
   - It picked the wrong folder, such as an example over production: name the right one in `use`.
   - A box opens the wrong building, or none: say which one in `same`. This is worth checking for every box, because a wrong match sends people to the wrong code.

   Containers that only start when someone asks for them are drawn as "Off by default". Don't describe those as part of the running system.

   Only facts from files belong here. A size or a wire without a file and line is refused.

### 3. Trace each journey

For every step that runs code, follow the calls from where it enters:

```bash
python3 SKILL/scripts/topdown.py trace REPO 'src/api/orders.py#create_order'
```

The output is a name-matched guess in reading order. Open the functions it lists, then write the real order into the step's `runs`. Leave out error handling, logging and small helpers, so 5 to 20 functions per step remain. This is what draws the green line inside a building, so a wrong order misleads people. For background work (queue consumers, cron, webhooks), trace the worker separately and make it its own step.

When there are too many steps to check by hand, set `start` to the entry function in place of `runs` and the builder fills in the trace. Then add a line to `notes` saying which journeys were traced automatically.

### 4. Build and check

```bash
python3 SKILL/scripts/topdown.py build REPO
```

It stops on mistakes in the plan and names them. Then it prints things worth a look. Fix what is real and rebuild. The result is `REPO/.topdown/topdown.html`.

Take two of its messages seriously:

- **"N of M proven, K only named there, L not found."** The builder looks for proof of every connection. Proven means a call, an import, a way in, or an address in the deployment files, and is drawn solid. Only named means the word is there and nothing more, and is dashed like the ones not found. For each dashed one, open the code. If the connection is real, add it to `proof` in the plan with the file and line. If you can't find it, remove it. The line is checked: it has to name one of the two sides, or carry the words to look for (`"file:line words"`), so don't point at a line that merely looks close. One wrong connection stated as fact costs more trust than ten honest gaps.
- **"Secrets written in the code itself."** The page is clean but the repo isn't. Tell the person which file and which kind, without the value, and suggest changing that secret.

If a browser tool is available, open the page and look at it once: every building should have a readable name, and picking a journey should light a connected path.

### 5. Hand over

Give the person the file and say in a few lines: how many parts and journeys, what you could not find (usually machine sizes), and anything you were unsure about. Mention that the page contains their source code, so sharing it shares the code. For people outside the team, build with `--share` and run the audit on it:

```bash
python3 SKILL/scripts/topdown.py build REPO --share
python3 SKILL/scripts/topdown.py audit REPO/.topdown/topdown-share.html --repo REPO
```

Don't explain how to use the page at length. It opens on the city alone; everything else is behind **View**. For questions about resources, load balancers or what talks to what, point to the **City | Wiring** switch at the top left (or the `W` key). City is the code, Wiring is what is deployed, and the switch stays on the same thing: from a building you land on its box, and from a box on its building. In a box, `starts` opens the file it runs. A journey picked under **View** lights up in both.

## Updating

When the code changes, run `build` again: code, line numbers and files refresh from the source, and the plan stays. It fails with a clear message if a function in a journey was renamed or moved. After bigger changes, `scan` again and compare `plan.draft.json` with the plan.

## Reviewing a change

```bash
python3 SKILL/scripts/topdown.py diff REPO --against main
```

This prints, as text ready for a pull request comment, what the branch changes in the system and not in the lines: new and removed boxes, connections, routes and tables, and changed copies or CPUs, each with its file and line. `--fail` exits with 1 when something changed, so a pipeline can ask for a second look, and `--out FILE` writes it to a file. When someone asks what a branch or pull request does to the architecture, start here. Add `build --changed main` if they also want to see it on the page.

## Options

| Option | Use |
|---|---|
| `build --changed main` | Also light up what changed since a branch or commit, including uncommitted work. Good for reviewing a pull request |
| `build --share` | For people outside the team: no code, file paths, line numbers, requests or notes. Writes `topdown-share.html` |
| `build --no-code` | Names only, but keeps paths and requests |
| `audit PAGE --repo REPO` | Check any built page for secrets and personal data, and list what it tells a reader |
| `build --out FILE` | Write somewhere else |
| `build --plan FILE` | Use another plan, such as one per team |
| `diff REPO --against main` | What a branch changes in the system, as text |
| `--tests` | Include test files, on any command |

## Limits to be honest about

- Calls are followed through imports and types, not by running the code. Calls made through dependency injection by name, reflection or an event bus are often missed; add those links by hand. Messages are the usual gap: the page shows who talks to the broker, not which service reads which topic.
- Python is read with a real parser. JavaScript, TypeScript, Go, Java, Kotlin, C#, Rust, Ruby, PHP, Swift, Scala, C, C++, Elixir, Dart, Lua and shell are read with patterns, so an unusual style can hide some functions.
- A floor shows up to 12 files and a room up to 20 functions, with functions on a journey first. The rest are listed by name in Details, and search finds them.
- Code files over 3 MB are not read. The scan names them.
- It shows how the system is built, not what it is doing right now. There is no live data.
- Wiring reads default values. A `.tfvars` file, a pipeline or a Helm values file passed at deploy time can change them. Files that can hold secrets are never used for numbers, and the page says so.
- Helm charts are read with their default values, with or without Helm installed. Charts they depend on that aren't in the repo appear by name, with a size only when the values file gives one.
- The start file is read from commands. A start script that builds its command at run time can hide it, and then the box links to its building instead.
- Scrubbing catches known shapes, real values from secrets files and random-looking strings. It can't recognise a password that looks like an ordinary word, or business information in a comment. Function and table names are never changed. Use `--share` and read the audit before sending a page outside the team.
