# Waydroid Extras Script

[Español](README.md) · [English](README_EN.md) · [Bable/Asturianu](README_AST.md) · [Guía ES](GUIA_DIDACTICA.md) · [Guía EN](GUIA_DIDACTICA_EN.md) · [Guía AST](GUIA_DIDACTICA_AST.md)

> Documentation available in Spanish, English and Asturian (bable).

## Description

Script to add Google Apps, microG, Magisk, ARM translation, Widevine and other extras to Waydroid.

## Main files

- `install_waydroid.sh`
- `main.py`
- `stuff/android_id.py`
- `stuff/fdroidpriv.py`
- `stuff/gapps.py`
- `stuff/general.py`
- `stuff/hidestatusbar.py`
- `stuff/houdini.py`
- `stuff/magisk.py`
- `stuff/microg.py`
- `stuff/mitm.py`
- `stuff/ndk.py`


## Requirements

- Git and a Bash terminal (Linux, macOS or WSL).
- Python 3 or PowerShell depending on the script.
- Execute permission: `chmod +x *.sh`.

## Installation

```bash
git clone https://github.com/BENDER35/waydroid_script_2026.git
cd waydroid_script_2026
chmod +x *.sh scripts/*.sh 2>/dev/null || true
```

## Usage

```bash
sudo apt install lzip python3 python3-pip
echo $XDG_SESSION_TYPE
```

Run `--help` to see the actual options.

## Automatic mirror

Bidirectional synchronization GitHub ↔ GitLab using GitHub Actions and GitLab CI. Tokens are stored as secrets (`GITLAB_TOKEN` on GitHub, `GH_TOKEN` on GitLab).

- GitHub: `BENDER35/waydroid_script_2026`
- GitLab: `BENDER_5000/waydroid_script_2026`

To force a manual sync, run `scripts/mirror-to-gitlab.sh` or `scripts/mirror-to-github.sh`.

## License

See the `LICENSE` file in the repository.

## Windows usage

- **WSL2 (recommended):** run `wsl --install`, open Ubuntu and use the `.sh` scripts as on Linux.
- **Native PowerShell:** the mirror scripts have `.ps1` versions in `scripts/`:

```powershell
$env:GITLAB_TOKEN = "your-gitlab-token"
.\scripts\mirror-to-gitlab.ps1
$env:GH_TOKEN = "your-github-token"
.\scripts\mirror-to-github.ps1
```

- If the main script is Bash-only, run it from WSL or Git Bash.
