# Code Review

## Current Findings

None.

## Resolved Findings

### ~~Low: Full-header toggle is not darkened because the selector does not match~~

**Fixed.** The dead `html.dark-mode #messagebody #full-headers` selector (which never matched
because `#full-headers` is a sibling of `#messagebody`, not a descendant) was replaced with a
direct `html.dark-mode #full-headers` rule in `dark.css`, overriding the light `color: #666666`
and `background-color: #EBEBEB` from `mail.css`.

### ~~Low: Message header cells keep white dividers in dark mode~~

**Fixed.** Added `html.dark-mode table.headers-table tr td { border-bottom-color: #333b44; }` to
`dark.css`, replacing the white `#FFFFFF` cell divider with a subtle dark separator.

### ~~Low: Compose contacts panel keeps a light outer background~~

**Fixed.** Added `html.dark-mode #compose-contacts { background-color: #171b20; border-color: #4e5964; }`
to `dark.css`, covering the light gray outer panel that surrounds the directory list and search area.

### ~~Low: Message header table can retain light styling in dark mode~~

**Fixed.** Added `html.dark-mode #messagebody table.headers-table` and
`html.dark-mode #messagebody #full-headers` overrides to `dark.css`, matching the ID
specificity of the `mail.css` rules. Also added `html.dark-mode table.headers-table tr td.header-title
{ color: #b8c0c8; }` to restyle the muted label column for dark mode.

## Earlier Resolved Findings

### ~~Low: Message view frame keeps a white background in dark mode~~

**Fixed.** Added `html.dark-mode #messageframe { background-color: #171b20; border-color: #4e5964; }`
to `dark.css`, covering exposed area around the message content in dark mode.

### ~~Low: Mailbox list keeps a white list background in dark mode~~

**Fixed.** Added `html.dark-mode #mailboxlist { background-color: #171b20; }` to `dark.css`,
so empty space in the mailbox list no longer shows white in dark mode.

### ~~Low: Settings and addressbook content frames keep light backgrounds in dark mode~~

**Fixed.** Added a dark-mode override in `dark.css` for `#prefs-frame`, `#folder-frame`,
`#identity-frame`, `#response-frame`, and `#contact-frame`, setting `background-color: #171b20`
so blank/loading frames match the dark UI instead of showing as light gray.

### ~~Low: Compose attachment list can remain white in dark mode~~

**Fixed.** Added `html.dark-mode #compose-attachments ul { background-color: #20262d; }` to
`dark.css`, overriding the `#FFF` set by `mail.css` on the nested `ul` inside the attachment
panel.

### ~~Medium: TinyMCE CSS block has an unmatched opening brace~~

**Fixed.** `common.css:1589` - the second `{` was replaced with `}`, closing the `.mce-tinymce`
rule correctly so that the following `.mce-panel.mce-toolbar-grp` rule is no longer swallowed by
CSS error recovery.

### ~~Low: About page remains light in dark mode because `.darkbg` is important~~

**Fixed.** Added `html.dark-mode .darkbg { background-color: #171b20 !important; }` to `dark.css`,
giving the dark-mode rule the specificity needed to override the `!important` on `.darkbg` in
`common.css`.

### ~~Medium: Color-mode value injected into JavaScript without JS-context encoding~~

**Fixed.** The template value is no longer placed inside a JavaScript string literal.
`includes/links.html` now emits the value into an HTML `<meta name="rc-color-mode">` attribute,
which is safely HTML-encoded by the browser parser. The script reads it via
`document.querySelector('meta[name="rc-color-mode"]').content` (a DOM property, not source-level
string interpolation) and then passes it through the `{light/dark/auto}` whitelist before use.

### ~~Medium: Message error views force a light background in dark mode~~

**Fixed.** Inline `style="background-color:#F2F2F2;"` removed from `templates/messageerror.html:9`
and `:48`. Both elements now carry a `watermark-frame` class. The light default and dark-mode
override (`html.dark-mode .watermark-frame { background-color: #171b20; }`) are defined in
`dark.css`.

### ~~Low: Standalone watermark page is permanently light~~

**Fixed.** `watermark.html` now includes a `@media (prefers-color-scheme: dark)` block that
switches the background to `#171b20`, consistent with the rest of the dark theme.

## Review Notes

- Static asset references in the CSS were checked, and no missing image files
  were found for the `url(...)` references reviewed.
- Most templates include `includes/links.html`, so the light/dark bootstrap has
  broad coverage across the skin.
- This was a static review. Roundcube was not run, so rendered browser behavior
  was not verified.
