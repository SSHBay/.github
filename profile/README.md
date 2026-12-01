### SSHBay

**Calm, native desktop workspace for managing Linux servers over OpenSSH.**

SSHBay connects through native OpenSSH (`ssh.exe`), trusts only host keys already pinned in `~/.ssh/known_hosts`, never asks for or stores SSH passphrases or `sudo` passwords, and never modifies `~/.ssh/config` or `~/.ssh/known_hosts`.

- **Open Source (`Apache-2.0`):** [SSHBay/sshbay](https://github.com/SSHBay/sshbay) - Windows x64 `v0.1.0` available (`NSIS .exe` and `WiX .msi` with `SHA256SUMS.txt`); macOS and Linux builds are planned.
- **Quick install (Windows PowerShell):** `irm https://sshbay.com/install.ps1 | iex`
- **Core workspace:** Fleet metrics & SQLite history, systemd/Docker/Podman workloads & Compose actions, live log streaming, guided Ubuntu helper updates with SHA-256 dry-run previews, ConPTY split/broadcast terminal, dual-pane SFTP (`SSHBay Commander`), SSH tunnels (`-L`/`-R`/`-D`), and 1-click RDP-over-SSH tunnels.
- **Links:** [sshbay.com](https://sshbay.com) · [Latest Release](https://github.com/SSHBay/sshbay/releases/latest) · [Quickstart](https://github.com/SSHBay/sshbay/blob/main/docs/QUICKSTART.md) · [Discussions](https://github.com/SSHBay/sshbay/discussions) · [Security Policy](https://github.com/SSHBay/sshbay/blob/main/SECURITY.md) · [SSHBay Pro (Planned)](https://sshbay.com/pro)
