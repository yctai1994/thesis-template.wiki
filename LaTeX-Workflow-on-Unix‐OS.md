# 🔧 Prerequisites

You must have `Homebrew` installed.
* Download and install the latest [Command Line Tools](https://developer.apple.com/download/all/).
* Follow the official instructions on the [Homebrew](https://brew.sh/) website to complete the installation.

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/howto-unix/01.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/howto-unix/02.png" width="640">

> Optional tools (recommended for a better terminal/editor experience):
> * [👻 Ghostty](https://ghostty.org/) (modern terminal)
> * [Zed](https://zed.dev/) (fast code editor)

# 📦 Step-by-Step Setup

## 1. Install `BasicTeX`

> From the MacTeX official documentation:
> BasicTeX is a minimal TeX distribution for users who do not want to download the full TeX Live suite. It includes the essential tools like TeX, LaTeX, pdfTeX, XeTeX, MetaFont, dvips, and MetaPost.

Run in Terminal:
```sh
brew install --cask basictex
```

## 2. Install TeX Live Utility (GUI for package management)

Run:
```sh
brew install --cask tex-live-utility
```

> ⚠️ After installation, open a new terminal window to ensure all CLI tools are recognized.

## 3. Compile with `make` to Download Packages

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/howto-unix/03.png" width="640">

In your LaTeX project directory (e.g., `~/path/to/thesis-template/`), run:
```sh
make text
```

* This will attempt compilation and report missing packages (press `Ctrl` + `D` to exit).
* Use `TeX Live Utility` to install the missing packages as needed.

<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/howto-unix/04.png" width="640">
<img src="https://raw.githubusercontent.com/yctai1994/thesis-template/refs/heads/main/howto-unix/05.png" width="640">

# 🛠️ Makefile Usage in This Repository

The Makefile provides three primary commands:
1. `make all`: Full build: includes citation numbering and all references.
2. `make text`: Fast compile: only updates text changes.
3. `make label`: Updates text and label references (e.g., ToC, figure/table numbers).