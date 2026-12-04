# .dotfiles

A collection of startup scripts. It sets out theme and user configuration for oh-my-zsh as well as aliases, and an Emacs configuration built around emacspeak.

It is written for the blind and as a result uses emacspeak for audio desktop functionality.

## What's in this repository

| File | Purpose | Where it goes |
| --- | --- | --- |
| `.zshrc` | Main zsh configuration: loads oh-my-zsh, the powerlevel10k theme, sets `EDITOR` to emacs | `~/.zshrc` |
| `.p10k.zsh` | powerlevel10k prompt configuration | `~/.p10k.zsh` |
| `custom/zoxide.zsh` | Sets up fzf key bindings and replaces `cd` with zoxide | `~/.oh-my-zsh/custom/` |
| `custom/nvm.zsh` | Loads nvm (Node Version Manager) | `~/.oh-my-zsh/custom/` |
| `custom/flutter.zsh` | Sets `ANDROID_HOME`, `JAVA_HOME` and `CHROME_EXECUTABLE` for Flutter development | `~/.oh-my-zsh/custom/` |
| `custom/eaf.zsh` | Adds `eaf-ssh` to the `PATH` when on a DUNE/NOvA machine | `~/.oh-my-zsh/custom/` |
| `zsh_aliases.zsh` | Assorted aliases and ssh shortcuts (`cmslpc`, `dune`, `lxplus`) | Optional, see below |
| `init.el` | Emacs configuration: emacspeak, ASTER, MELPA, lsp-mode, company, flycheck, theme | `~/.emacs.d/init.el` |

Everything is installed by **symlinking** the files from this repository into place, so editing a file here (and pulling updates with `git pull`) changes your live configuration immediately.

## Install

### Get the repository and setup environment

First, clone this repository using

```bash
git clone git@github.com:OrghoN/.dotfiles.git
```

Then `cd` into the directory using

```bash
cd .dotfiles
```

next, set the environment variable `$dotfiles` using

```bash
export dotfiles=`pwd`
```

The commands in the [Usage](#usage) section use `$dotfiles`, so run them from the same shell.

### Prerequisites

This set of scripts is designed to work with zsh as well as emacs and a whole bunch of packages for both of these pieces of software, so the prerequisites are grouped into broader categories.
You only need the prerequisites for the parts you use: the zsh setup and the emacs setup are independent of each other.

#### zsh Based Prerequisites

- **zsh:**
The set of startup files is designed for zsh which can be installed using instructions from [install zsh](https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH "instructions to install zsh")

- **oh-my-zsh:**
The files customize oh-my-zsh which is a framework to manage zsh files and themes. Install it from [oh-my-zsh installation instructions.](https://ohmyz.sh/)

- **Powerlevel10k:**
The theme being used is powerlevel10k which can be installed from [powerlevel10k installation instructions](https://github.com/romkatv/powerlevel10k)

- **zoxide:**
zoxide is a better `cd` tool and can be installed from [zoxide installation instructions](https://github.com/ajeetdsouza/zoxide "installation instructions for zoxide a smarter cd client")

- **fzf:**
Fuzzy finder used by `custom/zoxide.zsh` for key bindings and completion. Install it from [fzf](https://github.com/junegunn/fzf) or your package manager.

- **Optional:** [nvm](https://github.com/nvm-sh/nvm) (for `custom/nvm.zsh`, expected at `/usr/share/nvm/init-nvm.sh`), and the Android SDK, Java 21 and Google Chrome (for `custom/flutter.zsh`). Skip the matching `custom/` file if you don't need it.

#### Emacs prerequisites for the blind

- **emacs:**
For configuring emacs using these startup scripts, the first thing is to get emacs which can be found at [emacs installation instructions](https://www.pluralsight.com/resources/blog/cloud/how-to-install-emacs "installation instructions for emacs"). Emacs can be generally installed from the package manager for your linux distribution but also can be compiled from source.

- **emacspeak:**
The audio desktop for emacs. `init.el` expects it to be built from source in `/opt/emacspeak` (it loads `/opt/emacspeak/lisp/emacspeak-setup.el`). See [emacspeak](https://github.com/tvraman/emacspeak).

- **aster:**
ASTER (Audio System For Technical Readings) speaks mathematics. `init.el` loads it from `/opt/emacspeak/aster-math/ui`.

- **dtk-server / espeak:**
emacspeak needs a speech server. The espeak server shipped with emacspeak works with [espeak-ng](https://github.com/espeak-ng/espeak-ng), which must be installed and the server compiled as part of the emacspeak build.

- **sbcl:**
Steel Bank Common Lisp, used by SLIME. `init.el` expects it at `/usr/bin/sbcl`.

#### Other emacs prerequisites

These are emacs packages installed from [MELPA](https://melpa.org/) (which `init.el` sets up for you):

- **lsp-mode** and **lsp-dart:** language server support
- **company:** auto-completion
- **flycheck:** on-the-fly syntax checking
- **atom-dark-theme:** the colour theme
- **dart-mode**, **flutter**, **typescript-mode**, **yaml-mode**, **markdown-mode:** language modes
- **magit** and **forge:** git and GitHub/GitLab integration
- **slime:** Common Lisp development
- **auctex:** LaTeX editing
- **leetcode**, **obsidian**, **nvm:** miscellaneous tools

The language servers used by lsp-mode (for example the Dart SDK for Dart/Flutter) must be installed separately.

## Usage

### Set up zsh

Back up any existing configuration, then link the files into place:

```bash
# back up anything already there
[ -e ~/.zshrc ] && mv ~/.zshrc ~/.zshrc.bak
[ -e ~/.p10k.zsh ] && mv ~/.p10k.zsh ~/.p10k.zsh.bak

ln -s $dotfiles/.zshrc ~/.zshrc
ln -s $dotfiles/.p10k.zsh ~/.p10k.zsh
```

oh-my-zsh automatically sources every `*.zsh` file in `~/.oh-my-zsh/custom/`, so link in the custom scripts you want:

```bash
for f in zoxide nvm flutter eaf; do
  ln -s $dotfiles/custom/$f.zsh ~/.oh-my-zsh/custom/$f.zsh
done
```

To use the aliases, link them in the same way:

```bash
ln -s $dotfiles/zsh_aliases.zsh ~/.oh-my-zsh/custom/aliases.zsh
```

Then start a new shell (or run `exec zsh`). To re-run the prompt setup wizard, run `p10k configure`; it rewrites `~/.p10k.zsh`, which is the file in this repository, so commit the result if you want to keep it.

### Set up emacs

Link `init.el` into place:

```bash
mkdir -p ~/.emacs.d
[ -e ~/.emacs.d/init.el ] && mv ~/.emacs.d/init.el ~/.emacs.d/init.el.bak
ln -s $dotfiles/init.el ~/.emacs.d/init.el
```

Install the emacs packages. Start emacs and run:

**M-x** `package-refresh-contents` **[RET]**

**M-x** `package-install-selected-packages` **[RET]**

This installs every package listed in `package-selected-packages` in `init.el`. To install a single package instead, use **M-x** `package-install` **[RET]** followed by the package name, for example `atom-dark-theme`.

The first start-up may show errors (for example a missing theme) until the packages are installed; restart emacs afterwards.

### Customizing

- **Speech rate:** change `(dtk-set-rate 350 ...)` in `init.el`.
- **Paths:** `init.el` and the `custom/` scripts contain absolute paths (`/opt/emacspeak`, `/usr/bin/sbcl`, `/opt/android-sdk`, `/usr/lib/jvm/java-21-openjdk`). Adjust them to match your system.
- **Adding shell configuration:** put it in a new file in `custom/` and symlink it into `~/.oh-my-zsh/custom/`.

### Updating

```bash
cd $dotfiles
git pull
```

Because everything is symlinked, the changes take effect in the next shell or emacs session.
