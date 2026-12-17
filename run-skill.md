Run skill shape: full-text. This repository documents no launch procedure, so the steps below hold the whole of it and cite the file each one derives from.

## Prerequisites

None can be determined from this repository. At commit `759e299` it contains only `README.md`, `LICENSE` and `.gitignore`. There is no source code, solution or project file, `global.json`, `package.json`, Dockerfile or compose file, so no runtime or tool version is pinned anywhere.

The only stack hint is that `.gitignore` is the Visual Studio template (its header says it is from `github/gitignore` VisualStudio.gitignore). That suggests .NET tooling, but it is not evidence of a version or of which project types will be added. See Human steps.

## One-time setup

None documented. The repository has no restore, install, seed, generate or configure step to cite, and no file in it names an environment file or configuration. The `.gitignore` ignores `*.env` files (`.gitignore`), so any future environment file would be kept out of version control and has to be obtained separately.

## Launch

There is nothing to launch. This commit has no application, service, CLI or library to start (`README.md` only describes the project as "The Orlando Code Camp website and event platform"). Do not invent a launch command from the project name. See Human steps.

## How to know it is up

Not applicable. No port, health endpoint, log line or window is defined anywhere in the repository.

## Address or entry point

None. The repository has no entry point, URL, port, binary or socket. It is not a library either, because it has no code for a test suite or sample to exercise.

## Human steps

Every item below is a gap the repository does not answer. Fill them in rather than guessing.

1. **Find where the code lives.** Ask the maintainers of the Orlando-Codecamp GitHub organization whether the application code is on another branch, in another repository, or has not been committed yet. Only `main` at `759e299` ("Initial commit") was inspected.
2. **Get the runtime and tool versions.** Once code exists, the version pins (for example a `global.json`, `.nvmrc` or `.tool-versions`) will be in the repository. If they are not, ask the maintainers which SDK or runtime and which database or container runtime the platform needs.
3. **Get any secrets or configuration.** Nothing names a database, an identity provider, an email or payment service, or an environment file. Obtain connection strings and keys from the maintainers, and put them wherever the code ends up reading them (the `.gitignore` excludes `*.env`, so a local environment file is the likely place, but that is unconfirmed).
4. **Get the launch command, address and readiness signal.** None can be derived. Once code is committed, re-run discovery so this skill can cite the build files, launch directory, listening port and health signal.
5. **Re-run discovery after the first real commit.** This skill describes an empty project, so it will be wrong as soon as code lands.