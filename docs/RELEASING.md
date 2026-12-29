# Local release procedure

First-party source from 0.4.0 is GPL-3.0-only. Distribute the exact corresponding source with binary releases and retain third-party notices. Do not add GitHub Actions or hosted build usage.

1. Start with the reviewed source commit, an up-to-date compatible lockfile and a clean checkout. Confirm Cargo version/license and CHANGELOG.
2. Run the checks in `TESTING.md`, including browser checks for UI changes and isolated virtual CAN checks for acquisition changes. Record real physical acceptance separately when available.
3. Run `scripts/build_packages.sh`. It cross-builds for Linux ARM64 and x86-64 against glibc 2.28 and writes DEB, RPM, `.tar.gz` and `SHA256SUMS` to `release/<version>/`. Project details are in `scripts/package.env`.
4. Install the DEB and the RPM in containers of a matching architecture; run `can-to-mqtt version` and `validate-config`. A cross compile alone is not an execution test.
5. Check that no private configs, keys, tokens or logs are in the packages.
6. Tag `v<version>` and create the release with the packages, `SHA256SUMS` and the changelog notes.

Suggested repository description: **Read-only Linux CAN telemetry: guided local setup, standard OBD discovery, verified passive signals, and MQTT for racing.** Suggested topics: `socketcan`, `can-bus`, `obd2`, `mqtt`, `telemetry`, `motorsport`, `rust`, `gpl-3-0`.

The supported release artifacts are Linux ARM64 and Linux x86-64 plus corresponding source. macOS/Windows can compile the web preview/core, while real SocketCAN acquisition is Linux-only; ELM transports require a separate adapter service. Do not advertise standalone hardware support merely because a UI/core cross-compile succeeds.
