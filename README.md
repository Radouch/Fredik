# Skin Fredik for MediaWiki

This is a MediaWiki skin based on the Bootstrap library, intended for the website <https://www.franklinova-expedice.cz>, originally
created for [WikiSkripta](https://www.wikiskripta.eu) as **[Medik](https://www.mediawiki.org/wiki/Skin:Medik)**.

The main difference from the original Medik is the use of a custom SCSS file for styling, allowing you to customize Bootstrap variables. There are also changes to the footer layout and to the styling of the sidebar and search box.

Fredik 1.1.0 requires MediaWiki 1.43 or later and includes compatibility fixes for MediaWiki 1.47. Before upgrading a production wiki, test with the MediaWiki and extension versions you plan to deploy.

> **WARNING**
> This skin is rather a one‑off: there is no promise to develop it further (e.g., to keep it compatible with future MediaWiki releases).
> That said, all comments, bug reports, and suggestions are welcome.
> I strongly recommend trying the original Medik skin as well.

## Download

Download the source ZIP or tarball from the [Fredik releases page](https://github.com/Radouch/Fredik/releases). Use [Fredik 1.0.0](https://github.com/Radouch/Fredik/releases/tag/fredik-v1.0.0) if you need the exact previous release.

## Customization

1. Install [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/) on your machine.
2. Go to the folder where you extracted the skin files and install the required packages by running the following command in the terminal:

   ```bash
   npm install
   ```

3. Open the `resources/scss/_variables-custom.scss` file and customize the Bootstrap variables as needed. For more information about customizing Bootstrap, see <https://getbootstrap.com/docs/5.3/customize/overview/>.
4. Build the custom CSS by running the following command in the terminal:

   ```bash
   npm run build:bootstrap:min
   ```

- There is no way to customize the Bootstrap JavaScript file within this skin.
- If you can’t or don’t want to customize Bootstrap styles as described above, you can use the [original CSS files provided by Bootstrap](https://getbootstrap.com/docs/5.3/getting-started/download/) or provide your own compiled Bootstrap CSS. Place the file `bootstrap.min.css` in `resources/libraries/` in the skin folder.

## Installation in MediaWiki

1. Create a folder `Fredik` in the `skins/` directory of your MediaWiki installation.
2. Upload the contents of the skin folder from your machine, **excluding**: `node_modules/`, `.git`, `.github/`, `.vscode/`.

3. Add the following code at the bottom of your `LocalSettings.php`:

   ```php
   wfLoadSkin( 'Fredik' );
   // If you want to use it as default skin
   $wgDefaultSkin = 'fredik';
   ```

4. You can use all configuration parameters described on the **original Medik skin** page on MediaWiki:
   <https://www.mediawiki.org/wiki/Skin:Medik>
   but replace the `M` prefix with `Fr`, e.g. `$wgFredikColor` instead of `$wgMedikColor`.

There is one additional parameter specific to _Fredik_ — `$wgFredikSubtitle`. This is an optional subtitle shown after the site title on desktop.

For additional information, please visit the link above.

## License

Copyright (c) First Faculty of Medicine, Charles University

- This program is free software; you can redistribute it and/or modify
  it under the terms of the Creative Commons Zero v1.0 Universal
  license.
- This program is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
- This skin is based on the MediaWiki Skin:Example, provided under
  the CC0-1.0 license: <https://www.mediawiki.org/wiki/Skin:Example>
- This skin is using the Bootstrap library
  (included in 'resources/libraries/'), bundled with Popper.js, both
  provided under the MIT license: <https://getbootstrap.com/>
- This skin was originally created for WikiSkripta, a medical wiki
  project: <https://www.wikiskripta.eu>

See the [LICENSE.md](LICENSE.md) file for details.
