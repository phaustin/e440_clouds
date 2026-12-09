# Editing MyST markdown with math in Emacs

This setup uses `markdown-mode` with math highlighting, `cdlatex` for fast
LaTeX entry, `math-preview` to render equations inside the buffer, and
`edit-indirect` to edit an equation block in a LaTeX buffer. The config lives
in `~/repos/dotfiles/emacs_init.el` (which `~/.emacs.d/init.el` links to), in
the section headed `;; ---- MyST markdown + math ----`.

## 1. Config

```elisp
(use-package markdown-mode
  :ensure t
  :mode ("\\.md\\'" . markdown-mode)
  :init (setq-default markdown-enable-math t)
  ;; Bind here, not in math-preview's block: there use-package waits for
  ;; math-preview to load before binding, which never happens.
  :bind (:map markdown-mode-map
         ("C-c m p" . math-preview-at-point)
         ("C-c m a" . math-preview-all)
         ("C-c m c" . math-preview-clear-all)
         ("C-c m e" . edit-indirect-region))
  :config
  ;; C-c ' inside ```{code-cell} / ```{math} fences
  (add-to-list 'markdown-code-lang-modes '("{code-cell}" . python-mode))
  (add-to-list 'markdown-code-lang-modes '("{math}" . latex-mode)))

(use-package cdlatex            ; texmathp comes from AUCTeX
  :ensure t
  :hook (markdown-mode . turn-on-cdlatex)
  :init
  (setq cdlatex-math-symbol-prefix ?\;   ; keep ` free for MyST roles/fences
        cdlatex-sub-super-scripts-outside-math-mode nil)
  :config
  (define-key cdlatex-mode-map (kbd "TAB") nil)) ; keep markdown TAB cycling

(use-package edit-indirect      ; select a $$ block, C-c m e -> latex-mode buffer
  :ensure t
  :init (setq edit-indirect-guess-mode-function
              (lambda (&rest _) (latex-mode))))

(use-package math-preview       ; needs the npm helper, see section 2
  :ensure t
  :commands (math-preview-at-point math-preview-all math-preview-clear-all))
```

`cdlatex`, `edit-indirect` and `math-preview` are also listed in
`package-selected-packages`.

## 2. Installing

1. Restart Emacs. `:ensure t` installs the packages from GNU ELPA, NonGNU ELPA
   and melpa-stable. If `math-preview` isn't found on melpa-stable, add the main
   MELPA source or run `M-x package-install math-preview`.
2. Install the math-preview helper program with a system-wide Node (not the one
   in this repo's `.pixi` environment, which Emacs may not find from other
   directories):

   ```bash
   npm install -g git+https://gitlab.com/matsievskiysv/math-preview
   ```

## 3. Keys

| Key | Does |
|---|---|
| `C-c m p` | Preview the equation at point |
| `C-c m a` | Preview every equation in the buffer |
| `C-c m c` | Clear all previews |
| `C-c m e` | Edit the selected region (e.g. a `$$` block) in a LaTeX buffer; `C-c C-c` writes it back |
| `C-c '` | Edit a fenced `{code-cell}` or `{math}` block in its own buffer |
| `;a`, `;b`, … | cdlatex symbols (`\alpha`, `\beta`, …) |
| `C-c {` | cdlatex: insert a LaTeX environment |

`;` is the cdlatex prefix in prose too. To type a semicolon followed by a
letter, press `;` then a space, or use `C-q ;`.

## 4. Writing math in MyST

- Use `$...$` inline and `$$...$$` for display math, which markdown-mode
  highlights and cdlatex and math-preview recognize. Bare
  `\begin{align}...\end{align}` also works in MyST; cdlatex and math-preview
  recognize it, but markdown-mode doesn't highlight it.
- Label a display equation by putting the label right after the closing `$$`,
  then refer to it with the `eq` role:

  ```markdown
  $$
  \nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}
  $$ (gauss-law)

  As shown in {eq}`gauss-law`...
  ```

- Avoid `\(...\)`: mystmd doesn't appear to support it.
- A ```` ```{math} ```` directive with a `:label:` line won't render in
  math-preview, because the option line isn't valid MathJax input.
- Run `myst start` in a terminal for a live browser preview that reloads on save
  and checks cross-references.

## 5. Why these choices differ from the usual advice

- **cdlatex prefix moved from `` ` `` to `;`.** MyST uses backticks for code
  fences, `{code-cell}` and roles like `` {eq}`label` ``. With the default
  prefix, typing a fence would open the symbol menu.
- **cdlatex's `TAB` binding removed**, so `TAB` still folds headings in
  markdown-mode.
- **Keys under `C-c m`**, because markdown-mode already uses `C-c C-p` to jump
  to the previous heading.
- **`edit-indirect-region` for `$$` blocks.** markdown-mode's `C-c '` only
  works inside fenced code blocks.
- **Snippets:** use `tempel`, which this Emacs setup already has, rather than
  adding yasnippet.

## 6. Untested

- The `{code-cell}` and `{math}` lines in `markdown-code-lang-modes` assume
  markdown-mode treats the braces as part of the fence's language name. Try
  `C-c '` in a code cell to confirm.
