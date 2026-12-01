# bakung.css

> A modern, lightweight, zero-JS composable HTML-UI library designed for those who build on desktop and aim for mobile.

Bakung.css is a lightweight, pure-css framework offering config-free customization, and is easy to tweak without needing to know SASS/SCSS or even touch the original CSS file. We achieve this by leveraging CSS variables.

Although this is a pure-CSS framework with no built-in JavaScript, we provide dedicated CSS attributes that you can leverage to integrate your own custom scripts.

Our versioning is based on the year and month. Version 26.1.0 was launched in January 2026; all future releases, including minor updates, will follow this `year/month` format, for ex. `27.3.0` is release in March 2027.


**INSTALL**

```sh
npm i @bakung-ui/bakung.css
```

or

```sh
yarn add @bakung-ui/bakung.css
```

**Download**

https://github.com/bakung-ui/bakung.css/releases/latest/


**CDN**

https://app.unpkg.com/@bakung-ui/bakung.css@latest/

https://cdn.jsdelivr.net/npm/@bakung-ui/bakung.css@latest/


**REQUIREMENTS**

```html
<!DOCTYPE html>
<html lang="">
  <head>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Lato:wght@100;300;400&family=Montserrat:wght@100..900&family=Sometype+Mono:wght@400..700&display=swap" rel="stylesheet">

    <!--
    `@bakung-ui/minimax.css` is already bundled into `@bakung-ui/bakung.css`.
    Unless you are working with an unreleased or refactored version of the library,
    simply import or link it by adding:

      <link rel="stylesheet" href="./minimax/dist/minimax.css" />

    alternatively, if you prefer to build or refactor both libraries from source, use the following:

      <link rel="stylesheet" href="./minimax/css/index.css" />
      <link rel="stylesheet" href="./bakung/css/index.css" />

    When you are at the production stage, you only need one file.

      <link rel="stylesheet" href="./dist/bakung.css" />
    -->
  </head>
  <body>
  </body>
</html>
```


**CUSTOMIZE**

```
[MAIN FOLDER]
  ├ css                           // Files in here are editable
  | ├ _components.css             // You can edit, though only to a limited extent
  | ├ _helpers.css                // You can edit, though only to a limited extent
  | ├ _icons.css
  | ├ _utilities.css
  | ├ _variables.css
  | └ index.css                   // Entry file to merge css files
  └ dist
    ├ bakung-lite-utils.min.css         // Included _utilities.css
    ├ bakung-lite-utils.static.min.css  // Without variables
    ├ bakung-lite-vars.min.css          // Included _variables.css
    ├ bakung-lite.min.css               // Without _utilities.css & _variables.css
    ├ bakung-lite.static.min.css        // Without variables
    ├ bakung.css
    ├ bakung.min.css                    // You shall use this for production
    └ bakung.min.static.css             // Without variables
```

Feel free to customize files in the css folder especially _variables.css file.

To customize the styles to your preference, make sure `@bakung-ui/minimax.css` is installed , then you can either modify the minimax.css files directly or apply overrides within _variables.css and _styles.css file.

After making changes, run command `npm run build` to build your changes, check your new build files in dist folder.

When changing the `font-family` in your CSS, ensure you also update the corresponding font link in the HTML `<head>`.


## Browser support

* Chromium*
* Firefox
* Safari


## Contributing

Please read the [contribution guidelines](CONTRIBUTING.md) in order to make the
contribution process easy and effective for everyone involved.


## Plugin guideline

If you intend to create repositories or distribution packages related to bakung.css, please follow the bakung-ui guidelines to ensure discoverability and ease of use for the community, [See the guideline](CONTRIBUTING.md#plugin-guidelines).


##

[<img width="150" alt="image" src="https://github.com/user-attachments/assets/3f30b3fa-049a-47e0-a288-241f623c7325" />][npm-url] [<img width="150" alt="image" src="https://github.com/user-attachments/assets/66d52d95-465e-4d3e-a0f5-56922755507b" />][classic-yarn-url]
[![changelog]][changelog-url]

[npm-url]: https://www.npmjs.com/package/@bakung-ui/bakung.css
[classic-yarn-url]: https://classic.yarnpkg.com/en/package/@bakung-ui/bakung.css
[yarn-url]: https://yarnpkg.com/package?name=@bakung-ui/bakung.css
[changelog-url]: CHANGELOG.md
