---
title: 'Playpen: a container for coding agents'
description: 'A command that runs a coding agent in a locked-down container on one git repo. How it handles files, secrets, network and keys, and what it does not protect.'
date: 2026-12-19
updated: 2026-12-20
tags: ['playpen', 'rust', 'security']
---

[Playpen](https://github.com/jaimebuildsthings/playpen) is a new project. Its command, `pen`, runs a coding agent, such as Claude Code, in a locked-down container on the current git repo. I made it to isolate the environment agents run in and have tighter control over what they can reach. It also lets me experiment with new harnesses (the agent programs), models and local AI.

By default the agent can read and change the repo's files. It can't change `.git` or see files that look like secrets, and the only thing it can reach over the network is one model provider.

It's written in Rust and uses Podman for the containers. It has two harnesses so far: Claude Code and [Pi](https://github.com/jaimebuildsthings/playpen/tree/main/harnesses/pi), another coding agent.

## Using it

```sh
pen                             # your default harness and model, no internet
pen claude                      # Claude Code, on local Ollama
pen claude --anthropic          # Claude Code on a Claude subscription
pen --internet                  # allow the public internet for this run
pen --github                    # let the agent commit, push and use gh here
pen --org=acme                  # every repo in <root>/acme at once
pen --scratch                   # no repo, from any folder; nothing is kept
pen --scratch --persist         # same, working in this folder, so the work is kept
pen --shell                     # bash in the same sandbox
```

The model can come from Ollama or llama.cpp on the Mac, from OpenRouter, or from a Claude subscription.

Plain `pen` starts Pi with `qwen3.8:27b` on Ollama. Both defaults can be changed:

```sh
pen config harness claude         # harness for plain `pen`
pen config ollama.model <model>   # default Ollama model
```

To change them for one run, name the harness or pass the model: `pen claude --ollama <model>`.

Extra packages for the agent go in `~/.config/playpen/config`. `tools` are in every image, and a group is added only when its flag is used:

```
tools = imagemagick, npm:prettier@3.6.2
tools.video = ffmpeg, pip:yt-dlp      # added with `pen --video`
```

I used a video group in the [first video experiment with a local model](/log/playpen-local-model-video-report/).

When `pen` is started from a [Rex](https://www.superlogical.com/rex) terminal, the agent can open more agents in panes beside it with `pen-task`. They run in the same sandbox, at most 16 per run.

## The three parts

`pen` runs on the Mac. It finds the repo, works out which files to hide, reads any keys it needs from 1Password and starts the containers.

The other two parts control what the agent can reach. The file fence sits between it and the repo, and the gateway between it and the network.

## The file fence

The agent shouldn't see files like `.env`, `*.pem` or anything in `secrets/`. One way is to mount an empty file over each one, but a mount covers one exact name, and a Mac disk also answers to other spellings: `.ENV` opens `.env`.

So the fence is a filesystem of its own (FUSE), and it's the agent's only path to the repo:

- A name has to be spelled exactly as the folder lists it. Any other capitalization doesn't exist.
- Hidden files are left out of listings and can't be opened, created, renamed or removed.
- Files hidden at launch are also refused by their ID on the disk (device and inode), so a hard link or symlink to one doesn't work.
- A secret that is committed and unchanged stays visible but read-only, because the agent can read it in the git history anyway. `pen` lists these at launch.
- `node_modules` folders are the sandbox's own, built for Linux and kept per repo. The agent can't see or change the ones on the Mac. They start empty, so the agent has to install the packages once in a run with `--internet`.
- `.git` is read-only, unless the run uses `--github`.

Mounting the fence needs `SYS_ADMIN`, a powerful Linux privilege (a "capability"), so the container starts with it. The fence mounts itself, then starts the agent with every capability dropped.

## The gateway

The gateway is a second container, and the only thing the agent can reach over the network. It forwards model calls to the one selected provider and adds the API key itself, so the agent never has the key.

With `--internet` it also passes HTTP and HTTPS to public addresses. With `--github` alone it passes HTTPS to GitHub only. The local network, Tailscale and ports on the Mac stay closed.

## GitHub

With `--github` the agent can commit, push and use `gh`. This needs a GitHub App of your own, set up once. The steps are in the [README](https://github.com/jaimebuildsthings/playpen#github). `pen` uses the app to make a token that only works on that one repo, replaces the token every 50 minutes and revokes it when the run ends. The app's private key never leaves `pen`.

The repo's `.git` becomes writable for this, except for the hooks and most of the config. There is no signing key in the sandbox, so the agent is told to publish its commits through GitHub's API, where GitHub signs them as the app.

## What changed after the first version

- `pen` now defaults to its own Podman machine, named `playpen`, which only needs to share the folder the repos are in. The README sets it to 8 GiB of memory, because agents can get killed in the default 2 GiB.
- A secret can have a name no pattern matches, so `pen` now lists the files in `.gitignore` that the agent can still see.
- The repo is at `/workspace/<repo>` instead of `/workspace`, so the agent's path says which project it's in.
- `pen` can be installed with Homebrew, starting with version 1.0.0. The project has an MIT license.
- llama.cpp works as a local provider, next to Ollama.
- A local model starts loading while the containers get ready, so the first prompt doesn't wait for all of it.

## What it doesn't protect

- Files in the repo that match no hide pattern. The agent can change or delete them, and anything it writes runs outside the sandbox if I run it afterwards.
- Secrets already in the git history.
- Anything the agent reads. It goes to the model provider, and it can also go to GitHub with `--github` or anywhere public with `--internet`.
- The repo on GitHub, with `--github`. The agent can do anything the app is allowed to do there, such as merge pull requests or rewrite unprotected branches.
- The balance on a cloud key. The agent can spend it while it runs.
- Two runs in the same repo at the same time.

It also can't stop an escape from the container or the virtual machine.

The full list is in the [README](https://github.com/jaimebuildsthings/playpen#isolation).

## Installing it

You need macOS, git and Podman, plus Ollama or llama.cpp for local models. 1Password and its CLI (`op`) are required for anything that uses a key: OpenRouter, a Claude subscription and `--github`. Keychain support is coming soon.

First, give `pen` its own Podman machine. Change `$HOME/Code` to the folder your repos are in:

```sh
podman machine init playpen --memory 8192 --volume $HOME/Code:$HOME/Code
podman machine start playpen
```

Then install `pen` with Homebrew, which builds it from source and gets Rust for you:

```sh
brew tap jaimebuildsthings/playpen
brew trust --tap jaimebuildsthings/playpen   # Homebrew loads only trusted taps
brew install pen
```

Or build it from a clone, which needs Rust:

```sh
git clone https://github.com/jaimebuildsthings/playpen.git
cd playpen
cargo build --release
ln -sf "$PWD/target/release/pen" ~/.local/bin/pen
```

Keep the clone where it is, because a `pen` built this way reads files from it.

- **For Ollama,** start it and pull the model you want to use. For the default, that's `ollama pull qwen3.8:27b`.
- **For llama.cpp,** start `llama-server` on port 8080 and run `pen --llamacpp`.
- **For OpenRouter or a Claude subscription,** put the 1Password reference to your key in `~/.config/playpen/config`. The [README](https://github.com/jaimebuildsthings/playpen#config) shows the lines.

Then run `pen` inside one of your repos.
