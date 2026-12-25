<p align="center">
  <img src="images/demo.gif" width="960" alt="Topdown zooms from a whole shop system into one service, down to one function, and then shows how the same services are deployed.">
</p>

<h1 align="center">Topdown</h1>

<p align="center"><b>Understand your entire system. Not just your code.</b></p>

<p align="center"><sub>Works with any AI coding tool · Python 3.9+ · Nothing else to install · Runs on your machine</sub></p>

Topdown is a skill for your AI coding tool. Point it at a repository and it builds one interactive page: start at the whole system, zoom into a service, then a file, then a single function. Press one key to see how it is all deployed.

## Install

```bash
npx skills add balkars/skills
```

Add `-g` to have it in every project. Or copy `skills/topdown` into your tool's skills folder.

## Use

Ask your AI coding tool:

```text
Draw this codebase.
```

Or ask it something specific:

- What happens when a customer pays for an order?
- How are these services connected?
- Where does this service run, and how big is it?
- What does this branch change in the system?

## What you get

### The whole system on one page

Services are buildings, folders are floors and files are rooms. Zoom in until you are reading a function. Pick a user journey and follow it through every service it touches.

<img src="images/large-project.png" width="960" alt="Onyx, an open-source product, drawn as buildings in three districts: Backend, Data and Other code.">

### How it is deployed

Press `W` and the same services show up as they run: copies, CPUs, memory, load balancers, databases and queues. Select one to see what calls it, what it calls, and the file and line behind it.

<img src="images/one-service.png" width="960" alt="A cart service with one copy and 0.2 CPU. Payment, shipping and web call it, and it calls Redis and the catalogue. Each connection shows a file and line.">

### What a branch changes

Not the changed lines, but the changed system, ready to paste into a pull request:

```
$ python3 topdown.py diff . --against main

### What this changes in the system
Compared with `main`.

**Connections**
- new: cart → user [Kubernetes, Helm], HTTP 8080 (`cart/server.js:69`)

**What runs, and how big**
- changed: payment [Kubernetes, Helm], 1 pod × 0.2 CPU → 3 pods × 0.5 CPU (`K8s/helm/templates/payment-deployment.yaml:9`)

**Ways in**
- new: GET /cart-size/:id (`cart/server.js:68`)
```

## What it reads

| | |
|---|---|
| **Code** | Python, JavaScript, TypeScript, Go, Java, Kotlin, C#, Rust, Ruby, PHP, Swift, Scala, C, C++, Elixir, Dart, Lua, shell |
| **Deployment** | Docker Compose, Kubernetes, Kustomize, Helm, Terraform, CloudFormation |

It reads your files, so it shows how the system is built, not live traffic.

## Without an AI tool

The scripts also work on their own:

```bash
git clone https://github.com/balkars/skills.git
python3 skills/skills/topdown/scripts/topdown.py scan /path/to/your/repo
python3 skills/skills/topdown/scripts/topdown.py build /path/to/your/repo
```

Then open `.topdown/topdown.html` in that repository. On Windows, use `python` or `py` instead of `python3`.

The page contains your source code. To send it to someone outside your team, build it with `--share`, which leaves the code out.

## License

[MIT](LICENSE). The page uses [three.js](https://threejs.org), also [MIT](skills/topdown/assets/three.LICENSE.txt). The demo shows [Robot Shop](https://github.com/instana/robot-shop) by Instana, under Apache 2.0.
