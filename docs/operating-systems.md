# Choosing a Development OS: Linux, macOS or Windows

Choose by what you must build and where it runs. Personal preference comes second.

## Decide by Constraint

| If you need to | Use |
|---|---|
| Build or sign iOS and macOS apps | macOS |
| Build .NET Framework, WinUI or other Windows-only software | Windows |
| Develop kernels, drivers or Linux system components | Linux |
| Match Linux production servers | Linux, or WSL 2 and containers elsewhere |
| None of the above | The one your team supports best |

## Trade-offs

| OS | Strength | Cost |
|---|---|---|
| Linux | Closest to most servers; full system control | Hardware and commercial software support varies |
| macOS | Unix environment with integrated hardware | Apple hardware only; limited upgrades |
| Windows | Broad software, game and Microsoft tooling support | Linux workflows need WSL 2 |

## Tool Support

| Tool | Linux | macOS | Windows |
|---|---|---|---|
| Git, Neovim, WezTerm | Native | Native | Native |
| PowerShell 7 | Native | Native | Native |
| Bash | Native | Native (system version is old) | WSL 2 or Git Bash |
| Ansible control node | Native | Native | WSL |
| Linux containers | Native | Through a Linux VM | Through WSL 2 or Hyper-V |
| Window management | Hyprland and others | yabai and others | Built-in, PowerToys |

## Cross-Platform Pitfalls

- **Case sensitivity:** Linux is case-sensitive; macOS and Windows usually are not.
- **Line endings:** set them in `.gitattributes`.
- **Architecture:** check x86-64 and ARM64 images and binaries.
- **WSL 2 performance:** keep Linux projects in the Linux filesystem, not under `/mnt/c`.
- **Shell scripts:** test on every supported platform; command options differ.

## Recommended Setup

1. Pick one primary OS from the constraints above.
2. Reproduce the environment with version-controlled configuration.
3. Use containers to match production.
4. Run CI on every platform you claim to support.

Add a second OS only when a target platform requires it, because each one adds setup and testing work.
