# Ernie

<img src="src/renderer/icon.png" width="96" height="96" alt="Ernie ribbon e logo" />

My mom teaches and is doing a PhD. I’ve been thinking about what sort of application I’d give her if she wanted to use an agent to prepare a lesson from a few papers. In particular I’m interested in where she’d be when she wanted to check a reference.

Suppose she’s editing an activity the agent has suggested for her class. She has the paragraph in front of her. The agent has obligingly supplied a citation. All she has to do is go off and find the paper, find the passage in the paper, and find her way back to the paragraph she was editing.

It seems a bit silly for her to have to do this. Of the two parties to the conversation the agent is the one that knows where both paragraphs are. Could it put them next to one another?

I’m trying this out in Ernie, a desktop app I’m building on [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) and [Zenbu.js](https://github.com/zenbu-labs/zenbu.js). **It’s still in alpha.** The app can’t yet put the passage next to her paragraph. The website has demos of a few arrangements, which I set up by hand. What you can do in the app today is give an agent a folder, talk to it and watch it work. That’s what Theo is doing below.

[Install on a Mac](#install-on-a-mac) · [Try the demos](https://ernie.ta-0.com/) · [Read the introduction](https://ta-0.com/blog/introducing-ernie)

![Ernie home screen with agents in the sidebar and a message composer](website/public/screenshots/ernie-home.png)

## Install on a Mac

You’ll need:

- A Mac with Apple Silicon and macOS 12 or later. There’s no Intel build.
- An internet connection the first time you open Ernie.
- [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent#install) 0.9.3 or newer. Ernie doesn’t install it for you.

Prime Agent runs commands and edits files with your permissions, and Ernie doesn’t put it in a sandbox. For a first try, pick a folder you have a copy of.

1. Install Prime Agent, then run `prime-agent` in Terminal. Type `/login` and choose a model provider.
2. Download `Ernie-0.2.1-arm64-mac.zip` from the [0.2.1 release](https://github.com/thoriqakbar0/ernie/releases/tag/v0.2.1). Unzip it and move Ernie to your Applications folder.
3. Open Ernie. macOS will stop it, because I haven’t signed it with an Apple Developer ID or had Apple notarize it. If you’re happy to trust this download, go to **System Settings > Privacy & Security** and click **Open Anyway**. Apple explains [what that does](https://support.apple.com/en-us/102445#openanyway). It makes an exception for Ernie, so leave the rest of your security settings alone.
4. Wait for the window. The first time, Ernie downloads its dependencies before it shows you a window, so it can look as if nothing has happened. If the download fails, a window called **Ernie app history** opens. Check your connection and click **Try opening again**.
5. Look for **Connected** in the bottom right corner. Ernie starts Prime Agent in the background if it needs to, so you don’t have to leave it open in Terminal. If you see another status along the bottom, look it up under [connection problems](#connection-problems).
6. Choose a folder and a model under the message box. Then send something harmless:

   ```text
   What’s in this folder? Don’t change anything.
   ```

Your agent appears in the sidebar and answers in the conversation.

### What to expect from an alpha

- Ernie won’t tell you about new versions. Automatic updates are off, so check the [releases](https://github.com/thoriqakbar0/ernie/releases).
- The code on `main` is ahead of 0.2.1. The [changelog](CHANGELOG.md) lists what hasn’t been released.
- I keep a list of [known limits and unfinished checks](docs/verification.md#known-limits).

## Inside the app

### Make your agent yours

Choose a folder to work in and give your agent a name and a face.

![Agent customization in Ernie](website/public/screenshots/ernie-customize.png)

### Follow the work

See the agent’s runs and subagents alongside the conversation. Here, Theo is researching electricity trends with two subagents.

![Research session showing subagents and their requests](website/public/screenshots/ernie-research.png)

In my own case the pair of things I’d like to have in view changes even in the course of implementing a single feature. I start off wanting the plan next to the code. As soon as I break something, I’d much rather have the failing test alongside the offending change.

I’d like to find out how much of the arranging the agent can do for me as it goes along. That’s what I’m experimenting with in the Zenbu plugins. The work in Theo’s screenshot is real. Prime Agent’s daemon, the background process that runs the agents, did it.

## Find your way around the code

I often find myself including three or four files with a bug report for the benefit of a coding agent. If you’ve ever done this, you’ll know how much of the debugging goes into working out which three files to send.

For Ernie I keep a [map of the code](lat.md/lat.md) for this purpose.

| What I’m trying to find out | Where I’d look |
| --- | --- |
| Who owns this bit of state? | [Architecture](docs/architecture.md) |
| How long does an ID live? | [Data structures](docs/data-structures.md) |
| What should I see when it fails? | [UI](docs/ui.md) |
| Can I try that case on its own? | [Workflow](docs/workflow.md) |
| What have we actually checked? | [Verification](docs/verification.md) |

## Development

You’ll need Git, [Nub](https://nubjs.com) and [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent#install) 0.9.3 or newer. The repo’s cloud setup uses Nub 0.7.5 on Node 24. If you have npm, this installs that version of Nub:

```sh
npm install --global @nubjs/nub@0.7.5
```

Then get the code and its dependencies:

```sh
git clone https://github.com/thoriqakbar0/ernie.git
cd ernie
nub install
```

### Daily browser-first development

```sh
nub run dev
```

Ernie opens in your usual browser at `http://127.0.0.1:4310/?browser=1`. Press Control-C in Terminal to stop it.

There’s a mildly confusing consequence of my wanting to work on a desktop app in a web browser. If you go looking for Ernie in the Dock, you’re liable to conclude that it hasn’t started. If you go looking for Electron in Activity Monitor, you’re liable to conclude that it has. Zenbu 0.6.0 needs a copy of Electron to run its services, but I don’t need a window from it.

I’ve gone to this trouble so I can make a one-line change to the interface and have Vite put it in front of me without restarting everything else. It’s the same interface the desktop app uses. Behind it are the real Zenbu RPC calls, events, database replica, service hot reload and Prime Agent daemon.

It uses your everyday Prime Agent setup, so the sessions you see are your real ones. Ernie keeps its own development data in a browser profile inside the checkout:

```text
.zenbu/dev/browser/
├── db/
├── electron-user-data/
├── owner.json
└── runtime.json
```

If, like me, you’re apt to have more than one checkout on the go, bear in mind that two copies of Ernie can be talking to the same Prime Agent.

I install and update Prime Agent myself. Ernie looks for a daemon on Prime Agent’s original default socket, `prime-agent-<uid>/daemon.sock` in the temporary directory. If there isn’t one, Ernie starts it for me, and it keeps running when I quit Ernie. Prime Agent 0.10 uses a different socket by default, so you may end up with a second daemon alongside the one Terminal is using. See [daemon ownership](docs/architecture.md#prime-agent-version-boundary).

#### Two checkouts open at once

Give the second one its own port and profile:

```sh
ERNIE_DEV_PROFILE=review-42 ERNIE_DEV_PORT=4410 nub run dev
```

#### Connect to a different Prime Agent daemon

```sh
ERNIE_PRIME_AGENT_SOCKET=/absolute/path/to/prime-agent.sock nub run dev
```

#### Prime Agent works in Terminal but the desktop app can’t find it

Point Ernie at the program. `command -v prime-agent` prints its path.

```sh
ERNIE_PRIME_AGENT_EXECUTABLE=/absolute/path/to/prime-agent nub run dev
```

| Setting | What to expect |
| --- | --- |
| Profile | One running copy of Ernie per profile. A second one stops without touching the first one’s data. The profile’s `owner.json` and `runtime.json` are readable only by you and stay out of Git. Ernie hides the Zenbu token in its output. |
| Socket | Use an absolute path. Ernie checks that the daemon is compatible before it reads any sessions, and never stops a daemon it can’t use. |
| Executable | Use an absolute path. Without this setting, Ernie looks in `PATH` and the usual user and system bin directories. It skips `node_modules` and never installs Prime Agent. |
| Disposable restart test | Set `ERNIE_PRIME_AGENT_START_DAEMON=0` so Ernie connects but never starts a daemon. Start your own with `PRIME_AGENT_CODING_AGENT_DIR` set to a fresh temporary directory, and put its socket in there too. Keep test data away from your usual agent directory. |

#### Connection problems

Look along the bottom of the window. **Connected** is on the right. The statuses below appear on the left, and mean the same in the installed app.

| Status | What to do |
| --- | --- |
| **Connecting** | Wait. Ernie tries three times. |
| **Starting** | Wait. Prime Agent can take up to 30 seconds. |
| **Not installed** | Install Prime Agent with [its own installer](https://github.com/PrimeIntellect-ai/prime-agent#install), which puts it where Ernie looks. Then choose **Retry connection**. In a checkout, you can set the executable path as above instead. |
| **Incompatible** | Update Prime Agent to 0.9.3 or newer, then choose **Retry connection**. |
| **Disconnected**, **Unavailable** or **Failed** | Run `prime-agent --version` in Terminal to check that Prime Agent works, then choose **Retry connection**. |

### Split development modes

```sh
# Real Zenbu and Prime Agent host without opening a browser
nub run dev:server

# Attach the stable browser gateway to an existing dev:server
nub run dev:web

# Real visible Electron application with isolated desktop development state
nub run dev:desktop
```

`dev:web` needs `dev:server` running in another terminal with the same profile. Without it, the command fails. I’d rather know I’d forgotten to start the server than spend the afternoon trying out a mock.

## Verification ladder

Here’s roughly the order in which I try things. There’s little point in opening a desktop window to see if I’ve got a type wrong. On the other hand, I’m going to want one eventually if the thing I’ve been working on is opening windows.

The browser tests need Google Chrome. They also need Cypress, which has its own `package.json`, so install it once:

```sh
(cd cypress && nub install)
```

```sh
# Quick check: generated types, then the typecheck
nub run dev:check

# Daemon boundary integration tests
nub run test:integration

# Real browser, Zenbu RPC, Prime Agent session creation, and Vite HMR
nub run test:integration:browser

# Everything above, plus lint, package boundaries, the code map and a staged source build
nub run check

# Real Electron renderer startup without Cypress
nub run test:desktop-smoke

# Full isolated Electron user journey; reserve for integration milestones
nub run test:e2e
```

Open Cypress interactively only when debugging a browser or Electron journey:

```sh
nub run test:integration:browser:open
nub run test:e2e:open
```

The browser, desktop smoke and end-to-end tests each get their own database, agent directory, socket and Electron profile. They don’t touch your real sessions, and the temporary directories go away when the tests exit.

`nub install` also sets up a commit hook. It runs type generation, the typecheck, the StyleX lint, the integration tests and `nub run lint:debt`. That last one needs [debtmap](https://github.com/iepathos/debtmap) on your `PATH`.

### Unused code

| Command | What’s covered |
| --- | --- |
| `nub run lint:unused` | Knip checks files, exports and dependencies. |
| `knip.json` | Zenbu service discovery, injected views, Nub scripts and browser entry points |
| Package scopes | Separate scopes for Cypress and the cloud tools |
| Exceptions | Zenbu’s Electron builder, cloud tools called from shell scripts and system binaries |
| Overrides | Prime Agent companion packages resolve transitively at pinned versions. |

### Structural conventions

```sh
nub run konsistent validate
nub run konsistent
```

The first command checks the rules file. The second checks the code against it. I’ve deliberately left the second out of `nub run check`, because it exits with an error as long as I have outliers left to look into.

## Reference snapshots

I keep referring to bits of T3 Code and Effect. It would be a bit much to ask you to check out both projects just to see what I’m referring to. This puts the bits I use in `repos/`, which Git ignores.

```sh
nub run repos:sync
```

If you already have one of them checked out, you can save yourself the download. Put its path in `repos.local.json`, which Git also ignores. Your checkout has to contain the commit in `repos.lock.json`.

```json
{
  "sources": {
    "t3code": "/absolute/path/to/t3code"
  }
}
```

I do check in `repos.lock.json`. It lists the remotes, commits and paths, so you get the same snapshots without having to arrange your home directory to my liking. The sync downloads only those paths and leaves out the Git history.

## Build and release

You can build the app on an Apple Silicon Mac without publishing anything:

```sh
nub run release:check
nub run release:build
```

The archive ends up in `dist/`. Like the published one, it’s signed ad hoc, without a Developer ID or notarization.

The next two commands are for me. **Both publish without asking first.** They run a few checks, push the source to the `release` branch, push the current branch and a version tag, and create a GitHub release.

| Command | What it publishes |
| --- | --- |
| `nub run release:preview` | A prerelease |
| `nub run release:prod` | The latest release |

Each version can be published once, so a new release starts with `nub run release:prepare` and a new version number. `nub run release:build:signed` makes a signed and notarized build if you’ve set up Apple credentials. The [release workflow](docs/releasing.md) has the full steps and checks.

## License

Ernie is licensed under the [MIT License](LICENSE).
