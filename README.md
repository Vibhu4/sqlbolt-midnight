# SQLBolt Midnight

Current release: **v1.3.0**

A true-black, site-wide UserCSS theme for [SQLBolt](https://sqlbolt.com/), designed for the Stylus browser extension.

## Install with Stylus

1. Install **Stylus**: <https://github.com/openstyles/stylus#installation>.
2. Open Stylus → **Manage** → **Write new style** (or use the import option if shown).
3. Paste the contents of `sqlbolt-midnight.user.css` into the editor and save. Alternatively, open the `.user.css` file or its hosted raw URL to use Stylus's UserCSS installer.
4. Open <https://sqlbolt.com/lesson/> and hard-refresh with `Ctrl+Shift+R`.

## Publish it for others

### GitHub (recommended; supports updates)

1. Create a **public** GitHub repository, for example `sqlbolt-midnight`.
2. Upload `sqlbolt-midnight.user.css` to the repository root and commit it.
3. Open the CSS file on GitHub, select **Raw**, and copy its raw URL. It will look like:

   `https://raw.githubusercontent.com/USERNAME/sqlbolt-midnight/main/sqlbolt-midnight.user.css`

4. Share that raw URL. Anyone with Stylus can open it and install the style. Keep the same file path and increment the `@version` field when publishing updates.

### UserStyles.world

You can also submit the `.user.css` file to <https://userstyles.world/> for gallery discovery.

## Changelog

- **1.3.0** — Rebuilt the stylesheet around a site-wide light-background neutralizer. Unknown lesson/example wrappers no longer depend on guessed class names; image/media content is preserved and intended dark surfaces are reapplied to tables, editors, controls, menus and code samples.

- **1.2.0** — First lesson-example wrapper pass.
- **1.1.0** — Near-black palette and table overrides.
- **1.0.0** — Initial release.

## Firefox navigation flash

A short flash of unstyled content can still occur before Stylus injects the style during navigation. Try enabling **Instant inject** in Stylus settings and restarting Firefox. Whether this helps depends on the Firefox/Stylus version; CSS cannot style a document before the extension injects it.

## License

MIT. You may use, modify and redistribute this style with attribution and the license notice retained.
