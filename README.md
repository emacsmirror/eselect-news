# eselect-news

Emacs package for reading Gentoo news from:

```sh
eselect news read all
```

![eselect-news demo](demo.webp)

## Command

- `M-x eselect-news`

## Keys

- `q` quit window
- `g` refresh content
- `n` next section (expands target section)
- `p` previous section (expands target section)
- `r` toggle read/unread for active section
- `RET` / `TAB` / `SPC` toggle expand/collapse for active section

Read/unread state is persisted in:

- `~/.emacs.d/eselect-news-state.el` (or equivalent `user-emacs-directory`)
