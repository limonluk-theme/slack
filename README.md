<p align="center">
    <img src="https://limonluk.com/icon-gece.svg" width="80" alt="Limonluk logo: a lemon slice with six coloured segments" />
    <h2 align="center">Limonluk for Slack</h2>
</p>

<p align="center">A soft, dusky colour scheme where every ANSI colour is the colour its name says.<br><b>Gece</b> for the night, <b>Sabah</b> for the morning.</p>

## Usage

1. In Slack, open **Preferences → Themes → Create a custom theme**.
2. Paste one of these:

**Limonluk Gece**

```
#191724,#191724,#26233a,#6ac9ce,#21202e,#e0def4,#7dbd7f,#e8777d,#191724,#ca8ace
```

**Limonluk Sabah**

```
#faf4ed,#faf4ed,#f2e9e1,#237a7f,#f4ede8,#4d476e,#467a48,#aa565a,#faf4ed,#915c94
```

The active channel is highlighted in cyan, your presence dot is green and mention badges are red.

3. Optional: to recolour the main message area too, load `css/limonluk-gece.css` (in dark mode) or `css/limonluk-sabah.css` (in light mode) with a CSS injector such as [custom-slack-css](https://github.com/openark/custom-slack-css).

## Building

The generated files come from the template and `palette.json`, which every Limonluk port shares:

```sh
python3 build.py template.css --ext .css --out css
```

## Credits

This port is adapted from [rose-pine/slack](https://github.com/rose-pine/slack) by the [Rosé Pine](https://rosepinetheme.com) team and contributors. Limonluk keeps Rosé Pine's neutrals and soft character, and moves each accent to its canonical ANSI hue. Please consider supporting [the Rosé Pine project](https://github.com/rose-pine).
