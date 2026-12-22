# dotfiles

The shell setup from my Arch Linux laptop: a ThinkPad X1 Carbon running Hyprland,
kitty and fish.

![neofetch on the laptop](archlinux.png)

Two small files, for the two shells I use.

## fish

[`config.fish`](config.fish) is the everyday one. It starts the
[Starship](https://starship.rs) prompt, lists files with
[lsd](https://github.com/lsd-rs/lsd), and saves some typing:

| Type | Get |
|---|---|
| `l` `la` `lla` `lt` | Long list, hidden files, both, or a tree |
| `..` `...` `.3` `.4` `.5` | Up one to five folders |
| `mkdir a/b/c` | Every folder in the path, not only the last |

## bash

[`.bashrc`](.bashrc) is the fallback:

| Type | Get |
|---|---|
| `ve` then `va` | Create a Python virtual environment, then enter it |
| `gh word` | Search the command history (this hides the GitHub CLI, if you use it) |
| `mnt` | The mounted drives, as a tidy table |
| `gmail` | A Google sign-in page in the browser |

## Try it

Install the tools (`neofetch` greets you in both shells), then copy the files. The
`-b` keeps a backup of any file you already have, with a `~` added to its name.

```bash
sudo pacman -S --needed fish starship lsd neofetch
```

```bash
git clone https://github.com/peterajhgraham/dotfiles.git
cd dotfiles
mkdir -p ~/.config/fish
cp -b .bashrc ~/.bashrc
cp -b config.fish ~/.config/fish/config.fish
```
