Color.js は 文字列化された色の解釈や、RGBA⇔HSLA/HSVA/YUVA の変換機能と、簡単なカラーフィルタ機能を提供します。



```js
var color = new Color("hsla(320, 50%, 25%, 0.2)");

// 注意:
// R,G,B,A は 0〜255 の値になります。
// 小文字の r,g,b,a は 0〜1 の値になります。h,s,l,v も同様に 0〜1 の値になります

// hsvA 成分を取り出します。h は 0..359, s は 0..1, v は 0..1, A は 0〜255 です
color.HSVA   // -> [320.625, 0.6666666865348816, 0.3764705955982208, 51]

// hslA 成分を取り出します。h は 0..359, s は 0..1, l は 0..1, A は 0〜255 です
color.HSLA   // -> [320.625, 0.5, 0.250980406999588, 51]

// RGBA 成分を Uint8ClampedArray で取り出します
color.RGBA   // -> [96, 32, 74, 51]

// R,G,B,A 成分を 0 〜 255 で取り出します
color.R      // -> 96
color.G      // -> 32
color.B      // -> 74
color.A      // -> 51

// R,G,B,A 成分を 0.0 〜 1.0 で取り出します
color.r      // -> 0.3764705882352941
color.g      // -> 0.12549019607843137
color.b      // -> 0.2901960784313726
color.a      // -> 0.2

// 色成分を文字列として取り出します
color + ""            // -> "rgba(96,32,74,0.20)"
color.toString()      // -> "rgba(96,32,74,0.20)"
color.toString(true); // -> "#60204a"
```

大量のピクセルデータを変換するための静的関数もあります。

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