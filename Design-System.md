## Breakpoint 斷點
參考 Bootstrap
```js
screens: {
  sm: '576px', // => @media (min-width: 640px) { ... }
  md: '768px', // => @media (min-width: 768px) { ... }
  lg: '992px', // => @media (min-width: 1024px) { ... }
  xl: '1100px', // => @media (min-width: 1280px) { ... }
},
```

## container 寬度
參考設計稿、Bootstrap <br>
暫時用 padding 調整寬度

## Color 顏色
```js
pirmary-light: '#E3E6E9',
primary-gray: '#748290', // text, border, footer
primary: '#2D3643',      // logo, title,
primary-dark: '#2D3643', // logo, title,

secondary: '#569DC3',    // botton

danger: '#EA5B5B'
```

## Grid System 格線
```js
container // 容器，Tailwind css 內建
flex -mx-2 // row，模仿 Bootstrap .row
px-2 w-full sm:w-1/2 lg:w-1-3 // column，模仿 Bootstrap .col
```