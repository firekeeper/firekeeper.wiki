> compass 提供了 Sass、Scss 的 Mixin 和函数

<!-- toc orderedList:0 -->

- [gird 栅格系统](#gird-栅格系统)
	- [`@mixin grid`](#mixin-grid)
	- [`@mixin make-grid($num)`](#mixin-make-gridnum)
- [layout 布局](#layout-布局)
	- [`make-table-layout($col, $width, $align)`](#make-table-layoutcol-width-align)
- [media](#media)
	- [`@mixin media($list)`](#mixin-medialist)
- [normalize](#normalize)
	- [`@mixin normalize`](#mixin-normalize)
- [unit 单位设置](#unit-单位设置)
	- [`@function strip-unit($value)`](#function-strip-unitvalue)
	- [`@function px($value)`](#function-pxvalue)
	- [`@function rem($value)`](#function-remvalue)
	- [`@function default-unit($value)`](#function-default-unitvalue)
	- [`@function u($value)`](#function-uvalue)
- [util](#util)
- [variables](#variables)

<!-- tocstop -->

## gird 栅格系统

### `@mixin grid`

创建 24 栅格系统。

Sass:

```sass
+grid
```

调用该 Mixin 后即可在页面中使用 class: `col-1` - `col-24` 或 `offset-1` - `offset-24`。

### `@mixin make-grid($num)`

$num: 将行等分成 \$num 列。

自行创建等宽的栅格样式。

当 24 栅格布局无法满足需求时，例如 5列 7列 9列 等，可以使用该 Mixin。

Sass:

```sass
.make-5-col
    +make-grid(5)
```

Css:

```css
.make-5-col {
    float: left;
    width: 20%;
}
```

## layout 布局

### `make-table-layout($col, $width, $align)`

$col: 设置 table 中有多少格 table-cell;

$width: 设置 table 的宽度，默认: 100%;

$align: 设置 table 的对齐方式，默认: middle;

创建 table 布局。

Sass
```sass
.table-layout
    +make-table-layout(3)
```

Css
```css
.table-layout {
    width: 100%;
    display: table;
}

.table-layout .table-layout-inner {
    width: 33.3333%;
    display: table-cell;
    vertical-align: middle;
}
```

## media

### `@mixin media($list)`

$list: 设置断点，类型为 list，默认值: \$media-list;

创建 media query 改变 html 的 font-size，用于移动端开发。

Sass:

```sass
+media
```

## normalize

### `@mixin normalize`

统一不同浏览器之间的样式。

Sass:

```sass
+normalize
```

## unit 单位设置

### `@function strip-unit($value)`

$value: 需要处理的值;

return: 去掉单位后的值;

移除值的单位。

Sass:

```sass
// 得到 100
strip-unit(100px)
// 得到 100
strip-unit(100%)
```

### `@function px($value)`

$value: 需要处理的值;

return: 转换单位后的值;

转换单位为 px。

Sass:

```sass
// 得到 100px
px(100)
// 得到 100px
px(100%)
```

### `@function rem($value)`

$value: 需要处理的值;

return: 转换单位后的值;

转换单位为 rem。

得到的结果会因 $design-size 和 \$root-size 而不同。

Sass:

```sass
// 得到 1rem
rem(100px)
```

### `@function default-unit($value)`

$value: 需要处理的值;

return: 转换单位后的值;

将值转换为默认单位，默认单位在 `variables.sass` 中配置。

```sass
$default-unit: px
// 得到 100px
default-unit(100)
$default-unit: rem
// 得到 1rem
default-unit(100)
```

### `@function u($value)`

$value: 需要处理的值;

return: 转换单位后的值;

如果单位已存在，则不处理值。

如果单位不存在，则使用默认单位。

Sass

```sass
$default-unit: rem
// 得到 100px
u(100px)
// 得到 1rem
u(100)
```

## util

## variables
