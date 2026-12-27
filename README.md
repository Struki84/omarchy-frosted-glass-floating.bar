# Frosted Glass Floating Bar

Omarchy's bar, floating: a gap on every edge and rounded corners. Everything else, including your layout and widgets, works like the built-in bar.

Made for the [Frosted Glass theme](https://github.com/Struki84/omarchy-frosted-glass-theme), whose `setup.sh` installs it. It works with any theme.

Needs Omarchy 4.6.2 or newer.

## Install

```bash
omarchy plugin add https://github.com/Struki84/omarchy-frosted-glass-floating.bar --enable
```

## Settings

Both go under `bar` in `~/.config/omarchy/shell.json`, in pixels:

```json
"bar": {
  "floatGap": 4,
  "cornerRadius": 4
}
```

| Setting | Default |
|---|---|
| `floatGap` | `6` |
| `cornerRadius` | the theme's corner radius |

To show the theme's own background color, set the bar background to opaque:

```bash
omarchy bar background opaque
```

## Update

```bash
omarchy plugin update omarchy-frosted-glass-floating.bar
```

## Remove

```bash
omarchy plugin remove omarchy-frosted-glass-floating.bar
```

This brings the built-in bar back.

## Keeping up with Omarchy

Based on `shell/plugins/bar` from Omarchy 4.6.3. All changes are in `Bar.qml`: search for `floatGap` and `floatRadius`.
