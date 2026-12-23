# OpenTTD Launcher 1.0.2

This patch fixes Linux game startup. If a game installed with 1.0.1 fails to start or reports `file too short`, select that version in the new launcher and click **Repair**. Repeat for each affected installation.

## Changes

- Linux installs and repairs now preserve shared library links in OpenTTD archives.
- The source repository's build and run scripts can now be executed directly on Linux and macOS.
- Maven now runs the JUnit 5 tests consistently, including new Linux archive checks.

## Download and run

| System | Download | Start |
| --- | --- | --- |
| Windows | `openttd-launcher-1.0.2-windows.zip` | Extract and run `launch.bat` |
| macOS | `openttd-launcher-1.0.2-macos.zip` | Extract and run `launch.command`, or `sh launch.sh` in Terminal |
| Linux | `openttd-launcher-1.0.2-linux.zip` | Extract and run `sh launch.sh` |

All packages use the same portable Java application and require **Java 21+ with desktop support** installed and available as `java`. Java and game data are not bundled. Packages are unsigned. Existing launcher preferences and installed games are retained.

`SHA256SUMS.txt` contains checksums for all ZIPs. The source archive includes launcher and runtime dependency sources. Licensed under GPL-3.0-only; separately downloaded archive tools retain their upstream licenses.
