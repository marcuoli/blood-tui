# blood-tui

Terminal dashboards for Blood 0.0.26. The import namespace is `dashboard`. Licensed under UPL 1.0.

## Usage

```blood
dashboard.frame("Status",["Ready"],"Q Quit",80,24)
```

The executable opens and closes the official terminal.Host at its service boundary. Only draw or poll while active. Use dispatch with the raw bytes, synthetic-report bit and page count, inspect State.quit and skip content refresh while paused. Keys 1 through 9 select pages. P toggles pause and Q requests exit. The caller owns refresh timing. repaint adds a home and clear prefix. frame supports deterministic rendering without accessing a device.

## Boundaries

The official terminal host uses platform FFI. Verify capabilities and terminal restoration on each target. Protect private data before formatting. This API does not own a network service or background event loop.

## Reproduce the contract

Use the official [Blood toolchain](https://github.com/anomalyco/blood/releases/tag/v0.0.26).
From an isolated checkout run the following commands.

```sh
blood pkg fetch
blood check
blood lint
blood test --engine vm
blood test
```

In a disposable copy, copy `probe.blood.txt` to `probe.blood`, then run
`blood build dashboard.main -o probe` and
`./probe`.
The expected output is `clients:paused`. The probe checks one shared behavior, not complete cross-language equivalence.

For consumers pin the reviewed Git commit of [blood-tui](https://github.com/marcuoli/blood-tui).
Inspect the capability and FFI declarations in package.blood and the transitive lock before granting access.
Review the compiler release notes, bundled documentation, upstream security advisories and lockfile changes together before upgrading.
