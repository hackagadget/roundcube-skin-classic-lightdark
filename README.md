# Roundcube Classic Light/Dark Skin

A fork of Roundcube's legacy `classic` skin with light/dark color mode support.

The skin keeps the Classic layout and assets, then adds:

- Light, dark, and auto color mode support
- System color-scheme detection for `auto`
- A dark stylesheet for the Classic interface
- Support for Roundcube mail layouts:
  - Left/right split
  - Top/bottom split
  - List only

The upstream Classic skin package contains Roundcube Webmail's development
theme and can be used, modified, and redistributed under the license terms
below.

## Installation

### Composer

Require the package from your Roundcube root:

```bash
composer require hackagadget/roundcube-skin-classic-lightdark
```

The `roundcube/plugin-installer` Composer plugin installs the skin automatically
into `skins/classic_lightdark/`.

### Manual

Copy this repository into your Roundcube `skins/` directory as
`classic_lightdark`:

```text
roundcube/
  skins/
    classic_lightdark/
      meta.json
      common.css
      dark.css
      templates/
      includes/
      images/
```

Then select the skin in Roundcube settings, or set it as the default:

```php
$config['skin'] = 'classic_lightdark';
```

## Color Mode

This skin advertises dark mode support in `meta.json`:

```json
{
  "config": {
    "dark_mode_support": true
  }
}
```

For user-selectable light/dark/auto preferences, install and enable the
generic `color_mode` plugin:

```php
$config['plugins'][] = 'color_mode';
```

The plugin stores the `color_mode` preference with one of these values:

- `light`
- `dark`
- `auto`

This skin reads that preference and applies `light-mode` or `dark-mode` to the
document before the skin stylesheets load.

## Layouts

The skin supports Roundcube's standard mail layouts:

- `widescreen`: left/right split, message list beside preview
- `desktop`: top/bottom split, message list above preview
- `list`: list only, no message preview

## Building and Modifying Skins

For information about building or modifying Roundcube skins, see the Roundcube
skins documentation:

<https://github.com/roundcube/roundcubemail/wiki/Skins>

## Attribution

This skin is derived from Roundcube's legacy `classic` skin.

Original Classic skin author:

- The Roundcube Dev Team

The theme uses icons originally designed by Stephen Horlander and Kevin Gerich
for Mozilla.org. In case of redistribution, giving credit to these artwork
creators is mandatory.

## License

The contents of this folder are subject to the Creative Commons
Attribution-ShareAlike License. It is allowed to copy, distribute, transmit,
and adapt the work by keeping credits to the original authors in this README
file.

See [LICENSE](LICENSE) and
<http://creativecommons.org/licenses/by-sa/3.0/> for details.
