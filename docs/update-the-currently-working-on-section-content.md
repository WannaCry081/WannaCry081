# Updating "Currently Working On" Section

Each row of the grid in [README.md](../README.md) is its own `<table>` with one `<tr>` and two cards.

## Card

Replace `REPO` (3 places) with the repository name:

```html
<td width="50%" valign="top"><a href="https://github.com/WannaCry081/REPO"><img src="https://github-readme-stats.vercel.app/api/pin/?username=WannaCry081&repo=REPO&bg_color=00000000&title_color=D97757&text_color=C9D1D9&icon_color=D97757&border_color=30363D&border_radius=14" width="100%" alt="REPO" /></a></td>
```

## Steps

- **Replace a project:** change `REPO` in that card's `href`, `repo=` and `alt`.
- **Add a row:** copy a whole `<table>…</table>` block, paste it below the last one with a blank line between, and edit its two cards. Don't add a `<br>`.
- **Remove a row:** delete its `<table>…</table>` block.

Keep an even number of cards so the grid stays 2×2.
