Color.js は、色の変換と簡単なカラーフィルタ機能を提供します。

```js
var color1 = new Color("hsla(320, 50%, 25%, 0.2)");
var color2 = new Color("pink");
var color3 = new Color(color2);
var color4 = new Color("#ffffff");
```

```js
// HSVA 成分を取り出します。h は 0..359, s は 0..1, v は 0..1, A は 0..255 です
color.HSVA   // -> [320.625, 0.6666666865348816, 0.3764705955982208, 51]

// HSLAA 成分を取り出します。h は 0..359, s は 0..1, l は 0..1, A は 0..255 です
color.HSLA   // -> [320.625, 0.5, 0.250980406999588, 51]

// RGBA 成分を 0..255 の値の配列(Uint8ClampedArray)で取り出します
color.RGBA   // -> [96, 32, 74, 51]

// R,G,B,A 成分を 0..255 の数値(UINT8)で取り出します
color.R      // -> 96
color.G      // -> 32
color.B      // -> 74
color.A      // -> 51

// R,G,B,A 成分を 0..1 の数値(Float)で取り出します
color.r      // -> 0.3764705882352941
color.g      // -> 0.12549019607843137
color.b      // -> 0.2901960784313726
color.a      // -> 0.2

// 色成分をRGBAの文字列やハッシュカラーで取り出します
color + ""                 // -> "rgba(96,32,74,0.20)"
color.toString()           // -> "rgba(96,32,74,0.20)"
color.toString("#rrggbb"); // -> "#60204a"
```

連続したピクセルデータを変換するための静的関数があります。

```js
var pixelData = [R, G, B, A, ...];

var hslAData = Color.RGBA_HSLA(pixelData) // -> [h, s, l, A, ...]
var hsvAData = Color.RGBA_HSVA(pixelData) // -> [h, s, v, A, ...]
var hsvAData = Color.RGBA_YUVA(pixelData) // -> [y,cb,cr, A, ...]

Color.HSLA_RGBA(hslAData) // -> [R, G, B, A, ...]
Color.HSVA_RGBA(hsvAData) // -> [R, G, B, A, ...]
Color.YUVA_RGBA(hsvAData) // -> [R, G, B, A, ...]
```

簡単なエフェクト関数もあります。

```js
var pixelData = [R, G, B, A, ...];

Color.reverse(pixelData)      // -> R,G,B それぞれが反転したピクセルデータになります。Aはそのままです
Color.effect(pixelData, hslA) // -> hslA の値で色相を変化させたピクセルデータになります。Aの値も変化させる事が可能です
Color.sepia(pixelData)        // -> セピアカラーに変化させたピクセルデータになります
Color.gray(pixelData)         // -> モノトーンカラーにさせたピクセルデータになります
```