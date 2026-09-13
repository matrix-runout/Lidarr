
# How to Contribute

We're always looking for people to help make Lidarr even better, there are a number of ways to contribute.

## Documentation

Setup guides, [FAQ](/lidarr/faq), the more information we have on the [wiki](https://wiki.servarr.com/lidarr) the better.

## Development

Lidarr is written in C# (backend) and JS (frontend). The backend is built on .NET 8 (SDK `8.0.421` exactly, pinned in [`global.json`](global.json)), and the frontend uses Node 20 and React.

## Where things live

A quick map before you dive in, so the paths in the steps below aren't guesswork:

- `src/NzbDrone.Core`: domain logic: indexers, download clients, metadata, media management. This is most of what Lidarr actually does.
- `src/Lidarr.Api.V1`: the REST API controllers the frontend (and third-party tools) talk to.
- `src/Lidarr.Host` and `src/NzbDrone.Console`: application startup and the console entry point; this is what you run.
- `src/Lidarr.Http`: the HTTP pipeline, including the code that serves the built frontend (see [Connecting the frontend and backend](#connecting-the-frontend-and-backend) below).
- `src/NzbDrone.SignalR`: real-time push updates to the UI.
- `frontend/src/Components`: shared UI building blocks (Table, Modal, Form, Menu, and so on).
- `frontend/src/Store`: Redux state (Actions, Selectors, Middleware).
- `frontend/src/<Feature>`: one folder per feature area: `Settings`, `Artist`, `Calendar`, `Wanted`, `Activity`, `Search`, and so on.
{.grid-list}

## Tools required

- An editor. Any of these work with this repo out of the box:
  - [Visual Studio 2022](https://www.visualstudio.com/vs/) (the free Community edition works) with the .NET 8 SDK component installed
  - [JetBrains Rider](https://www.jetbrains.com/rider/)
  - [VS Code](https://code.visualstudio.com/): this repo ships a working `.vscode/launch.json` and `.vscode/tasks.json`, so debugging works as soon as you install the extensions VS Code recommends for this workspace
{.grid-list}
- The [.NET SDK](https://dotnet.microsoft.com/download/dotnet/8.0), version `8.0.421` exactly (the version [`global.json`](global.json) pins). An SDK from a different patch on the same feature band may not satisfy the pin.
- [Git](https://git-scm.com/downloads)
- The [Node.js](https://nodejs.org/) runtime, version **20** (any minor or patch version within this)
{.grid-list}

> The application will **NOT** run on older versions such as `18.x`, `16.x`, or anything below 20.0. Due to a dependency issue, it also won't run on `21.x`, and is untested on other versions.
{.is-warning}

- [Yarn](https://yarnpkg.com/getting-started/install), required to build the frontend
  - Included with **Node 20**+ by default; enable it with `corepack enable`
  - On other Node versions, install it first with `npm i -g corepack`

If you'd rather not install any of this locally, see [Developing with a Dev Container](#developing-with-a-dev-container) below, it provisions everything on this list for you.

## Getting started

1. Fork Lidarr
1. Clone the repository into your development machine. [*info*](https://docs.github.com/en/get-started/quickstart/fork-a-repo)

## Developing with a Dev Container

{#developing-with-a-dev-container}

This repo includes a [Dev Container](https://containers.dev/) configuration (`.devcontainer/devcontainer.json`) that provisions the exact .NET SDK and Node version this project needs, with the frontend's LiveReload port and the C# Dev Kit extension already set up, so there's nothing to install locally.

- **VS Code**: open the cloned folder and choose **Reopen in Container** when prompted (or run the **Dev Containers: Reopen in Container** command). The container runs `corepack enable && yarn install` for you on first build.
- **GitHub Codespaces**: create a Codespace from your fork directly on GitHub; it uses the same configuration.

Once the container is up, everything under [Running Lidarr locally](#running-lidarr-locally) below works exactly as written, run those same commands inside the container's terminal.

## Running Lidarr locally

{#running-lidarr-locally}

> Run `yarn lint --fix` on any frontend change before committing, and `yarn stylelint-windows --fix` (`yarn stylelint-linux --fix` on Linux/macOS) for CSS changes. See [Code style](#code-style) below.
{.is-info}

### Backend: from an IDE

Visual Studio and Rider work identically here:

1. Open `src/Lidarr.sln`.
1. Confirm the startup project is `NzbDrone.Console` and the target framework is `net8.0`.
1. **Build** the solution first, this restores dependencies and confirms everything compiles.
1. **Debug/Run** to start Lidarr.

VS Code needs less: this repo's `.vscode/launch.json` and `.vscode/tasks.json` are already configured, so opening the folder and pressing **F5** builds and starts Lidarr for you.

### Backend: from the command line

For iterating quickly without an IDE:

```shell
dotnet run --project src/NzbDrone.Console/Lidarr.Console.csproj -c Debug --framework net8.0
```

This is the fast path for everyday development: it only rebuilds what changed and starts Lidarr directly. The `--framework net8.0` is required, `dotnet run` refuses to guess when a project declares `<TargetFrameworks>` even with a single value, which `Lidarr.Console.csproj` does.

> **Producing release-style build artifacts.** If you specifically need output that matches a release build, for example to test packaging, use the full build instead:
>
> ```shell
> dotnet clean src/Lidarr.sln -c Debug
> dotnet msbuild -restore src/Lidarr.sln -p:Configuration=Debug -p:Platform=Posix -t:PublishAllRids
> ```
>
> `-p:Platform` is `Posix` or `Windows` regardless of which OS you're building on, it selects the console or GUI variant, not your host OS. Output lands under `_output/net8.0/` (Posix) or `_output/net8.0-windows/` (Windows). This path is slower than `dotnet run` and isn't what you want for routine development.
{.is-info}

Either way, once Lidarr starts, open <http://localhost:8686>.

### Frontend

In a separate terminal, from the repository root:

```bash
yarn install
yarn start
```

`yarn start` watches the frontend source and rebuilds it on every save. It doesn't run a dev server of its own.

### Connecting the frontend and backend

{#connecting-the-frontend-and-backend}

This is the part that isn't obvious the first time: **there's no separate frontend URL to open.** In a debug build, the backend serves the frontend's compiled output directly, so the workflow is:

1. Start the backend once, using any of the methods above.
1. Run `yarn start` in a second terminal and leave it running.
1. Open <http://localhost:8686> and work from there.

Frontend edits rebuild automatically, and the open tab refreshes itself via LiveReload, no manual reload needed. **Backend edits require restarting the backend process**; `yarn start` has no effect on C# changes.

## Code style

{#code-style}

**Backend (C#):** style is enforced automatically. This repo's `.editorconfig` and StyleCop analyzers run as part of every `dotnet build`, with warnings treated as errors. If a build fails on something that reads like a style complaint rather than a logic error, that's the linter working as intended, fix the reported issue and rebuild.

**Frontend (JS):**

```bash
yarn lint --fix
```

**Frontend (CSS):**

```bash
yarn stylelint-windows --fix
```

(`yarn stylelint-linux --fix` on Linux/macOS.)

## Contributing Code

- If you're adding a new, already requested feature, please comment on [GitHub Issues](https://github.com/Lidarr/Lidarr/issues) so work is not duplicated (If you want to add something not already on there, please talk to us first)
- Rebase from Lidarr's develop branch, do not merge
- Make meaningful commits, or squash them
- Feel free to make a pull request before work is complete, this will let us see where its at and make comments/suggest improvements
- Reach out to us on the discord if you have any questions
- Add tests (unit/integration)
- Commit with \*nix line endings for consistency (We checkout Windows and commit \*nix)
- One feature/bug fix per pull request to keep things clean and easy to understand
- Use 4 spaces instead of tabs, this is the default for VS 2022 and WebStorm

## Pull Requesting

- Only make pull requests to `develop`, never `master`, if you make a PR to `master` we will comment on it and close it
- You're probably going to get some comments or questions from us, they will be to ensure consistency and maintainability
- We'll try to respond to pull requests as soon as possible, if its been a day or two, please reach out to us, we may have missed it
- Each PR should come from its own [feature branch](http://martinfowler.com/bliki/FeatureBranch.html) not develop in your fork, it should have a meaningful branch name (what is being added/fixed)
  - `new-feature` (Good)
  - `fix-bug` (Good)
  - `patch` (Bad)
  - `develop` (Bad)
- Commits should be wrote as `New:` or `Fixed:` for changes that would not be considered a `maintenance release`

## Unit Testing

Lidarr utilizes nunit for its unit, integration, and automation test suite.

### Running Tests

From an IDE, use its Test Explorer: Visual Studio, Rider, and VS Code (with the recommended C# extension) all support this directly via the included `NUnit3TestAdapter` package. Tests can be run all at once or one at a time.

From the command line, use the included `test.sh` script, which accepts 3 parameters:

```bash
test.sh <PLATFORM> <TYPE> <COVERAGE>
```

- `PLATFORM`: `Windows`, `Linux`, or `Mac`
- `TYPE`: `Unit`, `Integration`, or `Automation`
- `COVERAGE`: `Coverage` or `Test`

For example, to run the unit tests on Linux without collecting coverage:

```bash
./test.sh Linux Unit Test
```

> There's no Windows-native equivalent of `test.sh`. On Windows, run it through Git Bash or WSL, or use your IDE's Test Explorer instead.
{.is-info}

### Writing Tests

While not always fun, we encourage writing unit tests for any backend code changes. This will ensure the change is functioning as you intended and that future changes dont break the expected behavior.

> We currently require 80% coverage on new code when submitting a PR
{.is-info}

If you have any questions about any of this, please let us know.

## Troubleshooting first-time setup

{#troubleshooting-first-time-setup}

- **`yarn install` or `yarn start` fails, or `yarn` isn't found.** Run `corepack enable` first, see [Tools required](#tools-required) above.
- **The build fails with an SDK-related error.** Your installed .NET SDK doesn't match the exact version [`global.json`](global.json) pins (`8.0.421`). Install that version, or use the [Dev Container](#developing-with-a-dev-container), which pins it for you.
- **Frontend changes aren't showing up.** Confirm `yarn start` is still running with no errors in its terminal. If what you changed was backend (C#) code, remember the backend needs restarting, `yarn start` never touches it.
- **Port 8686 is already in use.** Another Lidarr instance, including a production install on the same machine, is already listening on that port. Stop it, or change the port for your dev instance under Settings → General → Host.
- **A build fails on what looks like a style complaint, not a logic error.** That's expected, see [Code style](#code-style) above.
- **Using the Dev Container: the backend won't start after the container builds.** Rebuild the container (**Dev Containers: Rebuild Container**) to pick up the latest `.devcontainer/devcontainer.json`. If it still fails, confirm the `dotnet` feature installed `8.0.421` as expected.

## Translation

Lidarr uses a self hosted open access [Weblate](https://translate.servarr.com) instance to manage its json translation files. These files are stored in the repo at `src/NzbDrone.Core/Localization`

## Contributing to an Existing Translation

Weblate handles synchronization and translation of strings for all languages other than English. Editing of translated strings and translating existing strings for supported languages should be performed there for the Lidarr project.

The English translation, `en.json`, serves as the source for all other translations and is managed on GitHub repo.

## Adding a Language

Adding translations to Lidarr requires two steps

- Adding the Language to weblate
- Adding the Language to Lidarr codebase

## Adding Translation Strings in Code

The English translation, `src/NzbDrone.Core/Localization/en.json`, serves as the source for all other translations and is managed on GitHub repo. When adding a new string to either the UI or backend a key must also be added to `en.json` along with the default value in English. This key may then be consumed as follows:

> PRs for translation of log messages will not be accepted
{.is-warning}

### Backend Strings

Backend strings may be added utilizing the Localization Service `GetLocalizedString` method

```dotnet
private readonly ILocalizationService _localizationService;

public IndexerCheck(ILocalizationService localizationService)
{
  _localizationService = localizationService;
}
        
var translated = _localizationService.GetLocalizedString("IndexerHealthCheckNoIndexers")
```

### Frontend Strings

New strings can be added to the frontend by importing the translate function and using a key specified from `en.json`

```js
import translate from 'Utilities/String/translate';

<div>
  {translate('UnableToAddANewIndexerPleaseTryAgain')}
</div>
```
