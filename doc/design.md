# lask-module-tools Design Document

`lask-module-tools` is a catalog of execution environments for the tools a Lask task most often runs: cloud CLIs, infrastructure tools and language toolchains. Each entry chooses an image, whose release a caller can change, and exposes, as keyword arguments, what a caller has to supply for that tool to work — its environment variables, its credentials, and the host directories it needs to see.

It replaces `lask-aws` and `lask-terraform`, which are to be retired. Their typed functions are not carried over.

Section numbers refer to the Lask specification (`lask/doc/spec.md`).

## 1. Goals

- One place where the image for each tool is chosen, so a project never has to find a working image or tag on its own — and can still run another release of it with `--image`.
- Every environment is configured by named arguments, not by knowing which variables a tool reads: `aws.env(profile = "dev")`, not `env = {"AWS_PROFILE": "dev"}`.
- Environments compose. A tool that needs another tool's credentials — the Terraform AWS provider, an Ansible dynamic inventory — takes them as a value, without the caller restating them.

## 2. Non-Goals

- No wrapper functions around the tools themselves. `$ aws s3 sync ...` and `$ go test ./...` are already the clearest way to say it, and a wrapper per subcommand is an API to keep in step with every release of the tool.
- No credential provisioning. The module forwards what it is given and never runs a login flow. For SSO, log in on the host and mount the resulting directory (§5.1): a container cannot do it usefully, because it cannot open the host's browser and its token cache is discarded with it.
- No container option a tool does not need (§4.5).

## 3. One Function per Tool

Every tool is a function returning a `Runnable`, the image and the run options it runs with:

```lask
aws.env(--image: Environment = #amazon/aws-cli:2.43.7, --profile: String | Null = null, ...): Runnable =
  runnable(image, env = ..., volumes = ...)
```

It serves both ways of running a command, because the environment of a command declaration is an ordinary expression (ch. 5, since lask#44):

```lask
command { "aws" } on tools.aws.env(profile = "dev")        // then `$ aws s3 ls`
check(): String = $[tools.aws.env(profile = "ci")] aws sts get-caller-identity
```

The declaration's environment is evaluated when a command runs, and may not have an effect. Every function here satisfies that: it builds a value from its arguments and from `get_env`, and runs nothing.

### Command words

A module can export command words, and a project imports them by name:

```lask
import command { "go", "gofmt" } from "tools"
```

A tool **exports its command words when its default environment is useful as it is**: a language toolchain usually needs nothing, so `go`, `node` and the rest export theirs, declared on the function called with no arguments.

A tool **does not export them when it needs configuring first**. `aws` with no profile and no credentials fails at the first call, so the declaration belongs to the project that knows which account to use. A project that needs it in several modules declares it once and exports it from its own module.

### Command schemas

An exported command word comes with a command schema (lask spec ch. 5) when its options are fixed by the program rather than by what a project installs; the README lists them. `npm`, `npx`, `bun` and `bunx` have none, because they take any configuration key as a flag, so a schema would advise against commands that work. `bazel` and `bazelisk` have none either: Bazelisk runs the release a project's `.bazelversion` names, so the image has no release to read, and a project defines Starlark flags (`--//pkg:flag`) of its own.

Each schema describes the release in the tool's default image, and is read from that release rather than from documentation. A tool's `schema` is a map from each of its words to its schema, and `schema_<version>` the same under the release's number; `schema` refers to the `schema_<version>` of the default image, and both are updated with it: the program's help, and, where it has one, the source that defines its flags. It is then checked against the program in both directions: every option it lists is one the program accepts, and every option name the program uses anywhere is one it lists wherever the program accepts it. A command is `closed` only where that holds; one whose options another program also defines — `go test` and `go vet`, `cargo clippy` — is left open, so an option it does not know is advised rather than rejected. A program that takes a long option shortened to a unique prefix (pip, make) says so with `abbreviations`. The rest of the schema language covers the other shapes the tools have: `prefix` for a value in the option's word (`java -Xmx2g`, `gcc -O2`, `mvn -DskipTests`, and `+` for `rustup +nightly`), `stops` where the words after an option belong to another program (`java -jar`, `node -e`), `subcommand_optional` where the first argument may be a subcommand or the program's own (`grype alpine:3.20` beside `grype db update`, `yq '.a'` beside `yq eval`), and `global` for options every subcommand takes (`stack`).

The schemas past the first few are generated: a script collects each word's help in its default image, reads the options and subcommands, and probes the program with every name — and with names made up, to learn how it answers one it does not know — to keep only what it accepts and to learn which options take a value. A spec is `closed` only where the probes told known from unknown names apart and the help named every option; otherwise it is left open. A word whose help is not enough, such as `ghc`'s, takes its names from the program's own list (`ghc --show-options`, `java --help-extra`, `node --v8-options`).

A project that runs another release with `--image` may find an option the schema does not list. It then declares the word itself, with or without the exported schema.

## 4. Function Conventions

### 4.1 Parameters

Every parameter is a keyword parameter with a default, so every function can be called with no arguments and every argument can be given from the CLI (11.2).

| Kind | Type | Default | Meaning of the default |
| --- | --- | --- | --- |
| Image release | `--image: Environment` | the image of the release this module was tested against | The image the tool runs and configures (§4.4). |
| Variable the tool reads | `String \| Null` | `null` | Not set. The variable is left out; `""` sets it to the empty string. |
| Secret | `String \| Null`, marked `!!` | `null` | Not set, and nothing registered for masking (6.10). A value is masked in the command log, including in the environment metadata, whatever the caller passed (12.3). |
| Host directory to read | `String \| Null` (a host path) | `null` | Not mounted. Mounted read-only when given. |
| Cache directory | `--cache_dir: String` | `""` | No cache. When given, mounted read-write at `/cache`, and the tool's cache variables point below it. |
| Tool-specific table | `Map<String, String>` | `{}` | Nothing. |
| Setups from other tools | `--with: Array<ToolSetup>` | `[]` | Nothing (§4.3). |
| Anything else | `--extra_env: Map<String, String>` | `{}` | Nothing. The escape hatch for a variable this module has no parameter for. |

A parameter whose values are a closed set or a fixed form takes a refinement type (4.7) rather than a bare `String`: `--base_access: BaseAccess | Null` (modes `"rw"`, `"ro"`, `"none"`), `--egress: Array<Egress> | Null` (`<host>:<port>`), `PortString` for a port held in a variable, the names of a cloud's regions, Go's targets and Kubernetes namespaces, and a tool's own set where its program defines one — `go.CgoEnabled`, `psql.SSLMode`, `trivy.Severities`, `trivy.ExitCode`. The shared ones are the assumed types of lask-module-types, aliased in `lib/common.lask` under the names this module has exported (`Egress`, `BaseAccess`, `AccessMode`, `PortString`), so one predicate serves every module that takes them; a tool's own set stays in its file. The help of each tool shows the predicate, a value from the command line is checked before anything runs (`E-CLI-USAGE`), and a value from a program when the environment is made (`E-RUNTIME-REFINEMENT`), naming the parameter rather than leaving the failure to the engine or the tool. A variable a program reads leniently — `TF_LOG`, `VAULT_SKIP_VERIFY`, Docker's sizes — is left a `String`: a refinement must never refuse what the program accepts.

The refinements are **assumed** (`where!!`), not proved. A proved refinement on a library's parameter is an obligation on every caller: a project that passes on a `String` it was given — a task's own `--egress`, a value read from a file — would have to prove it, or refine its own types to match, before `lask check` accepts it. An assumed one puts nothing on the caller: a value that is not proven passes `lask check`, one written out that breaks the predicate is the advisory `W-REFINEMENT-REFUTED`, and the check at run time stays at every crossing in either mode. `Egress` takes exactly the entries Lask takes, but for the groups of an IPv6 address, which Lask checks when the command runs (10.12). Each type a pattern decides also refuses a newline, since Lask matches a pattern line by line (15). The types are exported (`tools.Egress`, `tools.BaseAccess`, `tools.AccessMode`, `tools.PortString`), so a project that passes a value through can declare its own parameter with the same contract.

`null` meaning "not given" is the convention of the whole module, secrets included: a parameter that was not given is `null`, and the internal `vars` helper drops the `null` entries of a variable map. `""` is a value a caller may mean — `AWS_PAGER=""` is how the pager is turned off — so it is passed as given.

A path is always a host path, and is never expanded: Lask starts `docker` without a shell, so `~` reaches the daemon as a directory named `~`. The exported `home(path)` builds one under the invoking user's home directory.

### 4.2 Precedence

Variables are layered, the later layer winning on a name present in both:

1. The function's own defaults (e.g. `AWS_PAGER=""`)
2. `--extra_env`
3. Each `ToolSetup` in `--with`, left to right
4. The function's own named parameters

Named parameters win because they are the most specific thing the caller said. `--extra_env` sits below `--with` so that it can override a default but cannot silently undo a credential a setup supplies. Mounts are concatenated in the same order.

### 4.3 Composition: `ToolSetup`

```lask
type ToolSetup = Record<env: Map<String, String>, volumes: Array<String>>
```

A tool whose credentials other tools need publishes a second form, `<tool>_setup(...)`, taking the same parameters as its function and returning the variables and mounts instead of an environment. The function is defined over its own setup, so the two cannot drift. A setup carries none of its tool's defaults: `AWS_PAGER` concerns the AWS CLI, not the Terraform provider.

```lask
creds = tools.aws.setup(profile = "dev", config_dir = tools.home(".aws"))

// The Terraform image, with the AWS provider's credentials.
tf = tools.terraform.env(variables = {"app_version": "1.2.3"}, with = [creds])
```

The same `creds` value can be handed to `ansible.env(with = [...])` for an AWS dynamic inventory, and a future `gcloud.setup` slots into the same list.

### 4.4 The Image Release Is `--image`

Each tool takes its image as `--image`, an `Environment` whose default is the image of the release this module was written and tested against, and says how to run whichever it gets by giving it to `runnable` with its options (lask 15.5):

```lask
aws.env(--image: Environment = #amazon/aws-cli:2.43.7, ...): Runnable = runnable(image, env = ..., volumes = ...)
```

A project that needs another release says so at the call, as an image head, and nothing else changes: `tools.aws.env(image = #amazon/aws-cli:2.37.0, profile = "dev")`.

An image is named only by the head of an environment expression (lask 6.7), so either way it is a head someone wrote — the default here, or the caller's in their module — and is known without running anything:

- `lask envs list` reports it, and `lask sync` pulls it and pins its digest in the lock (10.3). The images required are the heads reachable from the project's entry module: a tool the project does not reach is not pulled, and a tool it reaches has its default image pulled even where the caller passes another.
- A run uses the pinned image, and never pulls it: an image that is not there is `E-IO-IMAGE-MISSING`, whose diagnostic names `lask sync`.
- `--image` cannot be given on the command line: no CLI argument can name an image (lask 11.2). `lask eval aws.env` runs the default.

`--image` is an `Environment`, never a `Runnable`: it carries the image and its image options (`platform`), and no run option. The run options are the tool's, given once in its `runnable` call (lask 8.8), so a caller's value for one of them goes in through the tool's parameters — `--extra_env`, `--with`, `--network` and the rest — and `aws.env(image = #amazon/aws-cli:2.37.0{ memory: "1g" })` is a type error.

Nothing checks that the image passed is the tool's: `aws.env(image = #node:24)` builds an environment that runs node with the AWS variables. It is the caller's choice, written where they make it.

A tool built from a recipe (§5.3, §5.10, §5.11) takes no `--image`. Its version is a build argument, and build arguments are literals (10.2), since they decide which image is built before anything runs. Its recipe is pinned the way every recipe is.

### 4.5 Container Options

A container option given `null` is left out (10.2), so a tool can take `--user: String | Null = null` and pass it straight to `runnable(...)`. A tool exposes an option only when it needs one: `network` for a client that reaches a server or a cluster — the database clients, `kubectl`, `helm`, the testing tools — and `init` and `shm_size` for `playwright`. Every other tool exposes variables and mounts only; one that needs more — a `user` for §11's root-owned files — adds the parameter and passes it through.

Every tool takes `--base_access: BaseAccess | Null = null` and passes it through, since every command mounts the project directory (10.5) and only the caller knows what of it a task may write: `"ro"` for a linter, `{".": "ro", ".terraform": "rw"}` for `terraform init`. It is what lets a task under a `within` constraint (10.11) run a tool at all: the run options are the tool's, given once, so a caller cannot add it afterwards (§4.4). It needs Lask 0.15.0 or later, which knows the option.

Every tool takes `--egress: Array<Egress> | Null = null` and passes it through as well, for the same reason: a container given `egress` reaches only the destinations it lists, through the proxy Lask starts beside it (10.12), and only the caller knows where a task may go. `null`, the default, leaves the network as it is, and `[]` lets the container reach nothing. A tool that also takes `--network` passes both on: Lask refuses the two together when the command runs, which is the caller's to resolve.

A tool whose program does not read the proxy variables Lask gives is told the proxy another way when `egress` is given. The JVM reads none, so `java`, `maven` and `gradle` put the proxy's system properties before `--java_tool_options` in `JAVA_TOOL_OPTIONS`, under the name and port every such container reaches the proxy by (`lask-egress-proxy:3128`). Maven's default transport reads a proxy only from `settings.xml`, so `maven` also selects its wagon transport, which takes the JVM's. ssh reads neither, and is left to the caller.

A tool whose registry is fixed by default exports the destinations it reaches, `registry_egress`. Each is the list lask-module-access gives that registry, where a constraint of the same destinations stands beside it for `within` and a live test fetches through the proxy with no other destination: `node` (`registry.npmjs.org:443`), `python` (`pypi.org:443`, `files.pythonhosted.org:443`), `go` (`proxy.golang.org:443`, `sum.golang.org:443`), and `maven` and `gradle` (Maven Central, `repo.maven.apache.org:443`). A project that adds a registry adds its host.

## 5. Catalog

Every function below is implemented. The README lists each one's default image and command words, by genre; this chapter records why each is built the way it is.

| Genre | Functions | Setups |
| --- | --- | --- |
| Cloud CLIs | `aws`, `gcloud`, `az` | `aws.setup`, `gcloud.setup`, `az.setup` |
| Languages | `python`, `node`, `go`, `java`, `maven`, `gradle`, `rust`, `cc`, `ruby`, `dotnet`, `deno`, `bun`, `haskell` | |
| Container orchestration | `kubectl`, `helm`, `kustomize` | `kube.setup` |
| IaC | `terraform`, `tofu`, `ansible`, `packer`, `pulumi`, `cdk` | |
| Database clients | `psql`, `mysql`, `redis_cli`, `migrate`, `flyway` | `psql.setup` |
| Git and code hosts | `git`, `gh`, `glab` | `git.setup`, `ssh.setup` |
| Build | `buf`, `protoc`, `bazel` | |
| Linters | `shellcheck`, `hadolint`, `tflint`, `golangci_lint`, `ruff`, `actionlint` | |
| Security scanners | `trivy`, `gitleaks`, `checkov`, `grype`, `syft`, `semgrep` | `registry.setup`, `docker.setup` |
| Secret managers | `vault`, `sops`, `op` | `vault.setup` |
| Everyday tools | `unix` | |
| Testing | `playwright`, `k6`, `grpcurl`, `newman`, `robot`, `ab` | |

Not in the catalog: container image tools (crane, skopeo, cosign, buildx), data and document conversion, documentation generators, and release tools. Each can be added by §9.

An image is chosen by these rules, in order:

1. **It has `/bin/sh`.** Lask runs every command through `/bin/sh -c` (10.5). A distroless or scratch image cannot run one: `registry.k8s.io/kubectl`, `anchore/grype`, `anchore/syft`. Where a publisher offers a variant with a shell, that variant is the default: `koalaman/shellcheck-alpine`, `hadolint/hadolint:*-alpine`, `ruff:*-alpine`, `grpcurl:*-alpine`.
2. **It is published for amd64 and arm64.** A developer's Mac is arm64 and CI is usually amd64. `google/cloud-sdk` on Docker Hub, `registry.k8s.io/kustomize/kustomize` and `gcr.io/bazel-public/bazel` are amd64 only.
3. **The publisher's own image**, where rules 1 and 2 allow it. Otherwise a well-kept community image: `alpine/k8s` for kubectl, Helm and Kustomize. Otherwise a recipe in `lib/images/` (§4.4): `unix`, `ansible`, `protoc`, `bazel`, `robot`, and `grype`/`syft`, whose binaries the recipe copies out of Anchore's images.
4. **An exact tag, down to the patch release and the base-image suffix,** in the default of `--image`. The lock pins its digest (§4.4); the exact tag is what tells a reader which release that is. A recipe pins its base by digest and its packages by version where the package manager allows.
5. **A release still in support.** In particular, not Node 20: it reached end of life on 2026-04-30. An LTS release where a tool has them: Node.js 26, Java 25, .NET 10, MySQL 9.7.
6. **Debian rather than Alpine where musl breaks the usual workflow:** `golang` (cgo and `-race` need a C toolchain), `rust`, `haskell`. Alpine elsewhere, for size.

### 5.1 `aws` / `aws.setup` (implemented)

| Parameter | Sets |
| --- | --- |
| `--image` | the image, `#amazon/aws-cli:<tag>`; default `#amazon/aws-cli:2.43.7` |
| `--profile` | `AWS_PROFILE` |
| `--region` | `AWS_REGION` and `AWS_DEFAULT_REGION` — the CLI and the SDKs read different ones |
| `--endpoint_url` | `AWS_ENDPOINT_URL` — LocalStack or another AWS-compatible endpoint |
| `--access_key_id` | `AWS_ACCESS_KEY_ID` |
| `--secret_access_key!!` | `AWS_SECRET_ACCESS_KEY` |
| `--session_token!!` | `AWS_SESSION_TOKEN` |
| `--config_dir` | mounts `<dir>:/root/.aws:ro` |

Default: `AWS_PAGER=""`. The CLI would otherwise hold output behind `less`, which blocks under `lask cmd` on a terminal.

Local use is `config_dir = tools.home(".aws")` after `aws sso login` on the host. The mount is read-only, so an expired token fails rather than being refreshed: the fix is to log in again on the host. CI passes the three credentials.

The access key id is not a `!!` parameter: it identifies a key and is not a secret, and masking it would hide from the log which key a run used.

### 5.2 `terraform` (implemented)

| Parameter | Sets |
| --- | --- |
| `--image` | the image, `#hashicorp/terraform:<tag>`; default `#hashicorp/terraform:1.17.3` |
| `--workspace` | `TF_WORKSPACE` |
| `--log` | `TF_LOG` |
| `--variables: Map<String, String>` | `TF_VAR_<name>` for each entry |
| `--cache_dir` | mounts at `/cache`; `TF_PLUGIN_CACHE_DIR=/cache` |

Defaults: `TF_IN_AUTOMATION=1`, `TF_INPUT=0`, so nothing ever waits on a prompt. Provider credentials come in through `--with`.

The plugin cache is the mount point itself, not a directory below it as for pip and npm. Pointed at `/cache/plugins` on an empty host directory, `terraform init` reports "The specified plugin cache dir /cache/plugins cannot be opened" (it goes on and installs anyway). The mount point always exists.

The parameter is `--variables`, not `--vars`: a parameter named `vars` would shadow the helper of `lib/common.lask` that drops the `null` entries.

`--variables` is how secrets reach Terraform: as `TF_VAR_*` variables of the environment, never on the command line. A secret value is masked if the caller bound it with `!!` — masking matches values, wherever they end up.

### 5.3 `ansible` (implemented)

A recipe, since there is no official image: ansible-core 2.22.1, with the SSH client, `sshpass` and Git, on the Python image `python` runs, pinned by its digest. Its version is part of the recipe, so it takes no `--image` (§4.4); a new version is a new release of this module.

| Parameter | Sets |
| --- | --- |
| `--config` | `ANSIBLE_CONFIG` (a path inside the project) |
| `--inventory` | `ANSIBLE_INVENTORY` |
| `--host_key_checking: Bool \| Null` | `ANSIBLE_HOST_KEY_CHECKING` |
| `--vault_password_file` | mounts the file read-only at `/run/secrets/vault-password`; `ANSIBLE_VAULT_PASSWORD_FILE` points to it |
| `--ssh_dir`, `--ssh_agent_socket` | as `ssh.setup` |
| `--cache_dir` | mounts at `/cache`; `ANSIBLE_COLLECTIONS_PATH=/cache/ansible/collections`, `ANSIBLE_ROLES_PATH=/cache/ansible/roles` |

Defaults: `PYTHONUNBUFFERED=1`, so a playbook's output reaches the command log as it happens (12.3) rather than when the buffer fills.

### 5.4 `go` (implemented)

| Parameter | Sets |
| --- | --- |
| `--image` | the image, `#golang:<tag>`; default `#golang:1.27.5-trixie` |
| `--goproxy` | `GOPROXY` |
| `--goprivate` | `GOPRIVATE` |
| `--goflags` | `GOFLAGS` |
| `--cgo_enabled` | `CGO_ENABLED` (`"0"` / `"1"`; a `String` so that "not given" exists) |
| `--goos`, `--goarch` | `GOOS`, `GOARCH` |
| `--cache_dir` | mounts at `/cache`; `GOMODCACHE=/cache/mod`, `GOCACHE=/cache/build` |

Defaults: `GOTOOLCHAIN=local`, so Go stays at the release its image holds: a `go.mod` asking for a newer one fails rather than downloading it into a container that is thrown away. The project is trusted by Git (§5.11), so `go build` can stamp its revision. A private module over https takes `with = [git.setup(token = ...)]`.

### 5.5 `node` (implemented)

| Parameter | Sets |
| --- | --- |
| `--image` | the image, `#node:<tag>`; default `#node:26.15.0-alpine3.25`, an LTS release |
| `--node_env` | `NODE_ENV` |
| `--node_options` | `NODE_OPTIONS` |
| `--registry` | `npm_config_registry` |
| `--npm_token!!` | `NPM_TOKEN`, for an `.npmrc` that reads `${NPM_TOKEN}` |
| `--cache_dir` | mounts at `/cache`; `npm_config_cache=/cache/npm` |

Default: `npm_config_update_notifier=false`, so npm prints no update notice into the command log.

### 5.6 `python` (implemented)

| Parameter | Sets |
| --- | --- |
| `--image` | the image, `#python:<tag>`; default `#python:3.15.3-alpine3.25` |
| `--index_url!!` | `PIP_INDEX_URL` — secret, since a private index URL often carries a credential |
| `--extra_index_url!!` | `PIP_EXTRA_INDEX_URL` |
| `--cache_dir` | mounts at `/cache`; `PIP_CACHE_DIR=/cache/pip` |

Defaults: `PYTHONUNBUFFERED=1` (as §5.3), `PYTHONDONTWRITEBYTECODE=1` — the project is bind-mounted and the container runs as root, so bytecode would leave root-owned `__pycache__` directories in the working tree — and `PIP_DISABLE_PIP_VERSION_CHECK=1`.

### 5.7 `java`, `maven`, `gradle` (implemented)

Java 25, an LTS release: `eclipse-temurin:25.0.5.1_2-jdk-noble`, `maven:3.10.2-eclipse-temurin-25-noble`, `gradle:9.9.4-jdk25-noble`.

| Function | Parameter | Sets |
| --- | --- | --- |
| all three | `--java_tool_options` | `JAVA_TOOL_OPTIONS` |
| `maven` | `--maven_opts` | `MAVEN_OPTS` |
| `maven` | `--cache_dir` | mounts at `/cache`; appends `-Dmaven.repo.local=/cache/m2` to `MAVEN_OPTS` |
| `gradle` | `--gradle_opts` | `GRADLE_OPTS` |
| `gradle` | `--cache_dir` | mounts at `/cache`; `GRADLE_USER_HOME=/cache/gradle` |

Maven runs in batch mode without transfer progress (`MAVEN_ARGS`), so the command log holds the build rather than a download meter.

### 5.8 `cc` (implemented)

`gcc:16.2.0`.

| Parameter | Sets |
| --- | --- |
| `--cc`, `--cxx` | `CC`, `CXX` |
| `--cflags`, `--cxxflags`, `--ldflags` | `CFLAGS`, `CXXFLAGS`, `LDFLAGS` |
| `--makeflags` | `MAKEFLAGS` |

The official `gcc` image has no CMake. A CMake entry needs a recipe, which this module can ship beside it (lask#48).

### 5.9 `playwright` (implemented)

| Parameter | Sets |
| --- | --- |
| `--image` | the image, `#mcr.microsoft.com/playwright:<tag>`; default `#mcr.microsoft.com/playwright:v1.66.0-noble` (Ubuntu 24.04) |
| `--shm_size` | the container's `/dev/shm`; default `"1g"`, `null` for Docker's 64MB |
| `--registry` | `npm_config_registry` |
| `--npm_token!!` | `NPM_TOKEN` |
| `--cache_dir` | mounts at `/cache`; `npm_config_cache=/cache/npm` |

Defaults: `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1`, `npm_config_update_notifier=false`, and the container options `init = true` and `shm_size = "1g"`.

The image carries the browsers of one Playwright release, so the tag of `--image` must match the `@playwright/test` version the project installs. The browsers are never downloaded: a mismatch fails at once rather than fetching them into a container that is thrown away. The init process reaps the browsers' child processes. Chromium runs out of Docker's default 64MB of shared memory; Playwright's own advice is `--ipc=host`, which Lask has no option for, and a larger `/dev/shm` does the same job without sharing the host's IPC namespace.

The tests run through `npx`, which is `node`'s command word, and a module exports one declaration per word, so `playwright` exports none. A project gives it where it is used, `$[tools.playwright.env()] npx playwright test`, or declares `npx` on it in a module that does not import `node`'s.

### 5.10 `unix` (implemented)

The everyday command-line tools in one image: bash, curl, wget, openssl, jq, yq, envsubst, GNU coreutils, findutils, grep, sed, awk, diff, file, tar, gzip, xz, bzip2, zip, unzip, rsync, make and the SSH client, and git, gh and glab for `git`, `gh` and `glab` (§5.11). A command string runs in one environment (ch. 5), so `curl -s … | jq -r .id` needs both in the same image; one image per tool would make every such pipeline a conflict.

No image on a registry holds this set, so it is a recipe, `lib/images/unix/Dockerfile`: Alpine 3.25 pinned by its digest, and the packages as Alpine's repository has them when the image is built. Like `ansible` it takes no `--image` (§4.4); `lask sync` builds it. Its parameters are `--with` and `--extra_env` only (a proxy, `HTTPS_PROXY`, is the usual one).

Exported words: the programs a project comes here for — `curl`, `wget`, `openssl`, `jq`, `yq`, `envsubst`, `rsync`, and the archivers. Not `git`, `gh`, `glab` or `ssh`, which need an identity, nor `make`, which is `cc`'s. The shell's own words (`grep`, `sed`, `awk`, `sort`, …) are in the image but not exported: every image has them, and a project that imported them would pull a string such as `npm test | grep ok` into this environment and conflict with `node`.

### 5.11 The Other Tools

The README gives each function's parameters. What is not visible from them:

- **Git in the mounted project.** The project belongs to the host's user and the container runs as root, so Git refuses it ("dubious ownership"), and so does whatever runs Git: `go build` stamping the revision, gitleaks reading history, semgrep listing files. Every tool that runs Git there trusts it through `GIT_CONFIG_*` (`safe.directory=*`). `git.setup` sets Git's configuration as a whole and always starts with that entry, so a tool given it stays trusted.
- **`git.setup` and tokens.** A token reaches every tool that clones through Git by rewriting `https://<host>/` and `git@<host>:` to https with the token in the URL (`url.<base>.insteadOf`), carried in `GIT_CONFIG_*`: nothing is written to a file, and the token is masked wherever it appears.
- **`git`, `gh` and `glab`** run in the image of `unix`, which carries them; a second image for Git alone would be built for nothing.
- **`kubectl`, `helm` and `kustomize`** share `alpine/k8s`, whose tag follows kubectl's release. It carries the AWS CLI, so an EKS kubeconfig's `aws eks get-token` works with `aws.setup` in `--with`; it has no GKE auth plugin. kubectl reads no variable for a context or a namespace; `kube.setup` sets Helm's and Terraform's.
- **The cloud setups** set each variable under every name the tools read: `CLOUDSDK_*` for gcloud and `GOOGLE_*` for the SDKs and Terraform; `ARM_*` for Terraform and `AZURE_*` for the SDKs. `az` does not log in from them by itself: the command runs `az login --service-principal` first.
- **The database clients** read what they can from the environment. `mysql` reads no user and no database, and `redis-cli` no host: those are set as variables for the command line (`MYSQL_USER`, `MYSQL_DATABASE`) or given there. `migrate` takes its database only on the command line, so `database_url` is `DATABASE_URL` for `-database "$DATABASE_URL"`.
- **`pulumi`** runs `pulumi/pulumi-nodejs` unless `--image` names another runtime's image, `#pulumi/pulumi-python:3.280.0` and the like: each holds one runtime, where `pulumi/pulumi` holds all of them at several times the size.
- **`cdk`** is a recipe, since AWS publishes no image of the CDK CLI: aws-cdk on the Node.js image `node` runs, with the Docker CLI. The CLI runs the app itself (`cdk.json`'s `app`), so the image is the app's runtime too; Node.js covers TypeScript and JavaScript, the languages most apps are written in, and an app in another language needs a runtime this image does not carry. The account is given by the parameters of `aws.setup` rather than through `--with`, since the CDK deploys to AWS alone. A container image asset is built by the Docker CLI against the daemon `docker.setup` hands it (10.7), which no default gives. Telemetry and the version check are off (`CDK_DISABLE_CLI_TELEMETRY`, `CDK_DISABLE_VERSION_CHECK`).
- **`bazel`** is Bazelisk, which runs the release `.bazelversion` names. Bazel's output root follows `XDG_CACHE_HOME`, so `--cache_dir` keeps it, and a build is incremental across runs.
- **`robot`** holds Robot Framework and RequestsLibrary; another library is installed in the same command. A browser library is better served by `playwright`.
- **`docker.setup`** hands a container the host's daemon, and so root on the host. No tool takes it by default; the caller asks for it (10.7).

## 6. Consumer Usage

```text
lask deps add tools --git https://github.com/lask-task-runner/lask-module-tools --rev <rev>
```

```lask
import * as tools from "tools"
import command { "go", "gofmt" } from "tools"        // toolchains: as they are

command { "aws" } on tools.aws.env(profile = "dev", config_dir = tools.home(".aws"))

test(): String = $ go test ./...
deploy(): String = $ aws s3 sync web/dist s3://my-bucket --delete

// Terraform with the same AWS account.
plan(): String = do {
  tf = tools.terraform.env(with = [tools.aws.setup(profile = "dev", config_dir = tools.home(".aws"))])
  $[tf] terraform -chdir=infra plan -input=false
}
```

## 7. Repository Layout

```text
lask-module-tools/
  LICENSE
  README.md             # conventions, the catalog, the setups, the tools
  main.lask             # the public API: `export { ... } from` lines only
  lib/
    common.lask         # ToolSetup, home, and what every tool is built from
    setups.lask         # ssh.setup, git.setup, docker.setup, registry.setup
    aws.lask            # one file per tool, or per family of tools
    java.lask           #   (java, maven, gradle), lint.lask, security.lask, ...
    images/
      unix/Dockerfile   # a tool's recipe, beside the files that name it
  example/
    main.lask           # a project using the module
  test/
    selftest.lask
  doc/
    design.md
```

Each tool lives in `lib/<name>.lask`, one file per tool, and `main.lask` re-exports each file as a namespace, `export * as go from "./lib/go.lask"`, so a project reaches it as `tools.go`. A tool's namespace holds `env(...)`, the function that returns its `Runnable`; `setup(...)`, when another tool can carry its credentials (§4.3); and, when its words have command schemas (§3), `schema` and `schema_<version>`. A setup no one tool owns has a namespace of its own: `ssh`, `docker`, `registry`, `kube`. Within the tree, a tool that uses another's setup imports that file as a namespace (`import * as ssh from "./ssh.lask"`). An import of a dependency reaches its `main.lask` and nothing else, so only what `main.lask` lists reaches a project. The helpers in `lib/common.lask` are public within the tree, where each tool's file imports them, and invisible outside it: `main.lask` exports none of them but `ToolSetup` and `home`. A tool's exported command words are re-exported with `export command { ... } from`.

A recipe lives under `lib/`, because a `dockerfile` path must stay inside the tree of the module that writes it (10.2): `lib/unix.lask` cannot name `images/unix/Dockerfile` at the repository root. For the same reason the selftest cannot write a recipe environment as a literal, and compares a recipe tool with itself.

The command line of this repository reaches a re-exported function as it reaches a declared one: `lask eval aws.env --profile dev`, `lask run aws.env --help`. From Lask 0.19.0 it also takes the path as words, `lask eval aws env --profile dev`, which is how the help and completion write it, and `lask run aws --help` lists the functions of the namespace. The `@example` lines keep the `.` form, which every supported Lask accepts.

## 8. Testing

1. **Static gate.** `lask check` on `main.lask`, `example/main.lask`, `test/selftest.lask` and `test/schemas.lask`, whose commands every command schema must accept. (`lask envs list` reports each image a tool's command words reach, §4.4.)
2. **Exact environments, without Docker.** An environment compares structurally, so `test/selftest.lask` states each expected environment in full and compares with `==`: the image `--image` picks, which variables are set, that `null` leaves one out while `""` sets it, the precedence of §4.2, and the mounts. It also gives each refined parameter (§4.1) a value that breaks it and one that keeps it, through a `String` so that `lask check` reports neither, and expects the first refused when the environment is made. `lask eval --module test/selftest.lask all`.
3. **Declarability.** The selftest declares a command on each function, so a function that stops being effect-free fails `lask check` (ch. 5).
4. **Smoke, with Docker.** Each tool's version command, through its declared command word: `lask sync --module test/selftest.lask`, then `lask eval --module test/selftest.lask smoke`. Every image is a head, in the selftest or as a tool's default, so `lask sync` pulls and pins each one it reaches.

## 9. Adding a Tool

1. Pick the image by the rules of §5 and update the catalog table.
2. Write `env(...)` in `lib/<tool>.lask` from what `lib/common.lask` provides, with `--image` defaulting to the chosen release's image (§4.4), and `setup(...)` only if another tool needs its credentials (§4.3).
3. Re-export the file from `main.lask` as a namespace, `export * as <tool> from "./lib/<tool>.lask"`. If its default environment is useful as it is (§3), declare its command words in its file and re-export them too, with `export command { ... } from`. Give a word a command schema read from the default image's release (§3), and add commands that run it to `test/schemas.lask`.
4. Add its cases to `test/selftest.lask`, and its section to the README.

## 10. Prerequisites in Lask

Every gap in Lask found while designing this module has been closed:

| | Was | Resolved by |
| --- | --- | --- |
| P1 | A recipe in an imported module was read from the importing project's directory. | lask#48 |
| P2 | A namespace import could not reach a name its target re-exports. | lask#45 |
| P3 | A container option could not say "not given"; `""` reached the daemon. | lask#49, lask#50 |
| P4 | Registry images were not pinned in the lock, and runs pulled by tag. | lask#47 |
| P5 | The CLI could not invoke a function its module re-exports. | lask#46 |
| P6 | A command word said nothing about its program's options, and a word its image lacked failed only when it ran. | lask#129 |

Before those: a command declaration takes a call or a namespace member as its environment, and command words can be exported and imported (lask#44).

## 11. Open Questions

- **Root-owned files in the working tree.** Every image here runs as root and the project is bind-mounted, so anything a tool writes there is root-owned on a Linux host. Running as the host user takes `user` (§4.5) and the host's uid.
- **SSH keys in a container.** A read-only mount of `~/.ssh` into a root container may be refused by `ssh` for file ownership. `ssh.setup` takes an agent socket instead, but its host path differs between Linux (`$SSH_AUTH_SOCK`) and Docker Desktop (`/run/host-services/ssh-auth.sock`), so the caller gives it.
- **`home()` on Windows**, where `HOME` is usually unset and `USERPROFILE` is the equivalent.
- **Next candidates.** `terragrunt`; the container image tools (crane, skopeo, cosign) with `registry.setup`; the Docker CLI and buildx with `docker.setup`; a CMake recipe beside `cc`.
