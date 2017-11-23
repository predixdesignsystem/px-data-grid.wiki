In order to add new icons to the custom font:

1. Open [IcoMoon projects](https://icomoon.io/app/#/projects)
1. Click <kbd>+ Import Project</kbd>
1. Select [px-data-grid-icomoon-font.json](https://github.com/vaadin/px-data-grid/wiki/px-data-grid-icomoon-font.json)
1. Add/change necessary icons
1. Click <kbd>Generate Font</kbd> at the bottom of the page
1. Assign a proper code to each icon (better to use `\e900+` codes)
1. Click Settings (cog icon) besides the "Download font" link
  - Uncheck "Support IE8"
  - Set font name to "px-data-grid-icons"
8. Click "Download font" at the bottom of the page
1. Find a file with `.woff` extension in zip-archive
1. Open [File to Base64 encoder](https://www.giftofspeed.com/base64-encoder/), upload `.woff` file and get its encoded version
1. Create font-face using this template:
```html
<style>
  @font-face {
    font-family: 'px-data-grid-icons';
    src: url(data:application/font-woff;charset=utf-8;base64,<paste-your-encoded-string-here>) format('woff');
    font-weight: normal;
    font-style: normal;
  }
</style>
```
12. Example of usage of icons:
```css
.some-element:before {
  content: '\e900';
  font-family: 'px-data-grid-icons';
}
```