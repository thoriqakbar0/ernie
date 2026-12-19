# Ernie

<img src="src/renderer/icon.png" width="96" height="96" alt="Ernie ribbon e logo" />

My mom teaches and is doing a PhD. I’ve been thinking about what sort of application I’d give her if she wanted to use an agent to prepare a lesson from a few papers. In particular I’m interested in where she’d be when she wanted to check a reference.

Suppose she’s editing an activity the agent has suggested for her class. She has the paragraph in front of her. The agent has obligingly supplied a citation. All she has to do is go off and find the paper, find the passage in the paper, and find her way back to the paragraph she was editing.

It seems a bit silly for her to have to do this. Of the two parties to the conversation the agent is the one that knows where both paragraphs are. Could it put them next to one another?

I’m trying this out in Ernie, a desktop app I’m building on [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) and [Zenbu.js](https://github.com/zenbu-labs/zenbu.js). **It’s still in alpha.** For an idea of how much of this I’ve got working, have a look at Theo below.

[Explore Ernie](https://ernie.ta-0.com/) · [Read the introduction](https://ta-0.com/blog/introducing-ernie)

![Ernie home screen with agents in the sidebar and a message composer](website/public/screenshots/ernie-home.png)

## Inside the app

### Make your agent yours

Choose a folder to work in and give your agent a name and a face.

![Agent customization in Ernie](website/public/screenshots/ernie-customize.png)

### Follow the work

See the agent’s runs and subagents alongside the conversation. Here, Theo is researching electricity trends with two subagents.

![Research session showing subagents and their requests](website/public/screenshots/ernie-research.png)

In my own case the pair of things I’d like to have in view changes even in the course of implementing a single feature. I start off wanting the plan next to the code. As soon as I break something I’d much rather have the failing test alongside the offending change.

At present I’ve done the arranging in the demos on the website. I’d like to find out how much of it the agent can do for me as it goes along. That’s what I’m experimenting with in the Zenbu plugins. The Prime Agent daemon already does the work you see in the screenshot.

## Development context

I often find myself including three or four files with a bug report for the benefit of a coding agent. If you’ve ever done this you’ll have some idea how much of the debugging consists of establishing just which three files to send.

For Ernie I keep a [map of the code](lat.md/lat.md) for just this purpose.

| What I’m trying to find out | Where I’d look |
| --- | --- |
| Who owns this bit of state? | [Architecture](docs/architecture.md) |
| How long does an ID live? | [Data structures](docs/data-structures.md) |
| What should I see when it fails? | [UI](docs/ui.md) |
| Can I try that case on its own? | [Workflow](docs/workflow.md) |
| What have we actually checked? | [Verification](docs/verification.md) |

## Development

Install dependencies with Nub:

```sh
nub install
```

### Daily browser-first development

```sh
nub run dev
```

There’s a mildly confusing consequence of my wanting to work on a desktop app in a web browser. If you run the above and go looking for Ernie in the Dock you’re liable to conclude that it hasn’t started. If you go looking for Electron in Activity Monitor you’re liable to conclude that it has.

The window you want is in your usual browser at `http://127.0.0.1:4310`. I’m running the production renderer there. I need a copy of Electron to keep the services in Zenbu 0.6.0 company, but I don’t need a window from it.

I’ve gone to this trouble so I can make a one-line change to the renderer and have Vite put it in front of me without restarting the host. I still have the real Zenbu RPC calls, events, database replica, service hot reload and Prime Agent daemon to try it out on.

Here’s where to look for the browser profile.

```text
.zenbu/dev/browser/
├── db/
├── electron-user-data/
├── owner.json
└── runtime.json
```

A detail worth bearing in mind if, like me, you’re apt to have more than one checkout on the go is that two copies of Ernie can be on speaking terms with the very same Prime Agent.

I install and update Prime Agent myself. If I haven’t started the daemon Ernie will start it for me. That doesn’t make it Ernie’s to dispose of when I quit. See [daemon ownership](docs/architecture.md#prime-agent-version-boundary).

#### Two checkouts open at once

```sh
ERNIE_DEV_PROFILE=review-42 ERNIE_DEV_PORT=4410 nub run dev
```

#### Sessions from another supervisor

```sh
ERNIE_PRIME_AGENT_SOCKET=/absolute/path/to/prime-agent.sock nub run dev
```

#### Prime Agent works in Terminal but the desktop app can’t find it

```sh
ERNIE_PRIME_AGENT_EXECUTABLE=/absolute/path/to/prime-agent nub run dev
```

| Setting or symptom | What to expect |
| --- | --- |
| Profile in use | One owner per profile. A second owner stops without touching live state. Runtime metadata stays local, mode `0600`, outside Git. The Zenbu token never appears in output. |
| Socket | Use an absolute path. The supervisor retains ownership. Ernie checks compatibility before reading sessions and leaves incompatible daemons alone. |
| Executable | Absolute `PATH` entries and usual user and system bin directories. No project `node_modules` or automatic installs. |
| **Starting** in the sidebar or footer | Up to 30 seconds on launch. Three attempts on an ordinary reconnect. |
| **Not installed**, **Incompatible** or a failure | Fix the installation or endpoint and choose **Retry connection**. |
| Disposable restart test | Set `ERNIE_PRIME_AGENT_START_DAEMON=0` for connect-only mode. Give `PRIME_AGENT_CODING_AGENT_DIR` a fresh temporary directory with the socket inside it. Keep fixtures away from your usual agent directory. |

### Split development modes

```sh
# Real Zenbu and Prime Agent host without opening a browser
nub run dev:server

# Attach the stable browser gateway to an existing dev:server
nub run dev:web

# Real visible Electron application with isolated desktop development state
nub run dev:desktop
```

If I try `dev:web` without a live `dev:server` for that profile it fails. I’d rather know I’d forgotten to start the server than spend the afternoon trying out a mock.

## Verification ladder

Here’s roughly the order in which I try things. There’s little point in my opening a desktop window to see if I’ve got a type wrong. On the other hand I’m going to want one eventually if the thing I’ve been working on is opening windows.

```sh
# Type generation, typecheck, boundaries, integration tests, and staged source build
nub run check

# Daemon boundary integration tests
nub run test:integration

# Real browser, Zenbu RPC, Prime Agent session creation, and Vite HMR
nub run test:integration:browser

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

The browser integration and desktop smoke tests have a database, agent directory, socket and Electron profile apiece. The temporary directories go away when the tests exit.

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

The first command will tell me whether I’ve got the schema right. I’ve deliberately left the audit out of `nub run check`. I can get a nonzero exit from it simply on account of having some outliers left to look into.

## Reference snapshots

I keep referring to bits of T3 Code and Effect. It would be a bit much to ask you to check out both projects in their entirety in order to see what I’m referring to. This gets you the bits I use in the ignored `repos/` directory.

```sh
nub run repos:sync
```

I can save myself even that download if I happen to have the checkout handy. Here’s an example of `repos.local.json`, which I also leave out of Git.

```json
{
  "sources": {
    "t3code": "/absolute/path/to/t3code"
  }
}
```

The file I do check in is `repos.lock.json`. It’s got the remotes, commits and sparse paths in it. That way you can get the same snapshots without having to arrange your home directory to my liking. The sync uses shallow filtered checkouts and strips the Git metadata.

## Preview and production

[Release workflow](docs/releasing.md)

```sh
nub run release:prepare 0.2.1
nub run release:check
# After review, verification, release notes, and commit:
nub run release:build
nub run release:preview
```

| Command | Signing |
| --- | --- |
| `release:preview`, `release:prod` | Preview and production both publish from the `release` source branch. Ad-hoc signing only, without Developer ID or notarization. |
| `release:build:signed` | Separate build with Apple credentials configured |

## License

Ernie is licensed under the [MIT License](LICENSE).
