# VirtualCameraPublisher

This repo contains the VirtualCameraPublisher project. This includes a Unity
Package for VirtualCameraPublisher which is included in the
[com.meta.xr.virtualcamerapublisher](./com.meta.xr.virtualcamerapublisher)
directory, and a sample Unity app which uses this package, in the
[VirtualCameraPublisherSample](./VirtualCameraPublisherSample) directory. Please
find more details about those in their respective READMEs.

## Installation

To install the Virtual Camera Publisher package into your Unity project, you can add it
locally, or via git:

### Installing with Git

Use the Package Manager to
[add the Git URL](https://docs.unity3d.com/Manual/upm-ui-giturl.html):

```txt
https://github.com/oculus-samples/Unity-VirtualCameraPublisher.git?path=com.meta.xr.virtualcamerapublisher
```

### Installing locally

Follow the instructions here:
[Installing a package from a local folder](https://docs.unity3d.com/2020.1/Documentation/Manual/upm-ui-local.html)

You can find full integration instructions in
[com.meta.xr.virtualcamerapublisher/README.md](./com.meta.xr.virtualcamerapublisher/README.md).

## License

This project is released under the Oculus SDK License. Please find details in
the [LICENSE](./LICENSE) file.

## Meta VR AI tooling

This repo is wired up for Meta VR AI tooling — `AGENTS.md`, `.vscode/extensions.json`, `.mcp.json`, `.cursor/rules/`, and a few client-specific dotfiles surface the **Meta VR extension** for VS Code/Cursor, the `metavr` MCP server, and the Meta VR skill set automatically.

Full toolchain, including Unity skills and per-client install instructions: [github.com/meta-quest/agentic-tools](https://github.com/meta-quest/agentic-tools).

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
