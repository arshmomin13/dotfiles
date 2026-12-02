# dotfiles

---

Install instructions for Stow:

```bash
git clone https://github.com/arshmomin13/dotfiles.git ~/dotfiles
cd ~/dotfiles
mkdir -p ~/.config
stow -t ~ stow
stow -t ~ ghostty nvim sublime yt-dlp zsh
```
