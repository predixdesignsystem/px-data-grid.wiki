In order to add new icons to the custom font:

1) Visit [IcoMoon](https://icomoon.io/app/#/select);
2) Select necessary icons there and click "Generate Font" at the bottom of the page;
3) Assign a proper code to each icon (better to use `\e900+` codes);
4) Click "Download font" at the bottom of the page;
5) Find a file with `.woff` extension in zip-archive;
6) Visit [File to Base64 encoder](https://www.giftofspeed.com/base64-encoder/), upload `.woff` file and get its encoded version;
7) Create font-face using this template:
```html
<style>
  @font-face {
    font-family: 'vaadin-custom-font';
    src: url(data:application/font-woff;charset=utf-8;base64,<paste-your-encoded-string-here>) format('woff');
    font-weight: normal;
    font-style: normal;
  }
</style>
```
8) Example of usage of icons:
```css
.some-element:before {
  content: '\e900';
  font-family: 'vaadin-custom-font';
}
```