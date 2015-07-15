Color.js が提供している API です。

- [new Color](#new-color)
- [Color#toString](#colorprototypetostring)
- [Color#RGBA](#colorprototypergba)
- [Color#HSLA](#colorprototypehsla)
- [Color#HSVA](#colorprototypehsva)
- [Color#YUVA](#colorprototypeyuva)
- [Color#R](#colorprototyper)
- [Color#G](#colorprototypeg)
- [Color#B](#colorprototypeb)
- [Color#A](#colorprototypeb)
- [Color#r](#colorprototyper)
- [Color#g](#colorprototypeg)
- [Color#b](#colorprototypeb)
- [Color#a](#colorprototypeb)
- [Color.RGBA_HSLA](#colorrgba_hsla)
- [Color.RGBA_HSVA](#colorrgba_hsva)
- [Color.RGBA_YUVA](#colorrgba_yuva)
- [Color.HSLA_RGBA](#colorhsla_rgba)
- [Color.HSVA_RGBA](#colorhsva_rgba)
- [Color.YUVA_RGBA](#coloryuva_rgba)
- [Color.reverse](#colorreverse)
- [Color.effect](#coloreffect)
- [Color.sepia](#colorsepia)
- [Color.gray](#colorgray)

## new Color

`var color = new Color(value:Color|String|NumberArray|Uint8Array|Uint8ClampedArray|UINT32 = 0x000000)` は新しい Color インスタンスを生成します。

value には色として有効な値を指定できます。値が無効な場合は、透明な黒(transparent)を指定されたとみなします。

```js
var R = 255;
var G = 128;
var B = 0;
var A = 128; // 0.5

new Color();
new Color(new Color("transparent")); // コピーコンストラクタ
new Color("red");
new Color("#ff0000");
new Color("rgb(255,0,0)");
new Color("rgba(255,0,0,1.0)");
new Color("hsl(360,100,100)");
new Color("hsla(360,100,100,1.0)");
new Color("hsv(360,100,100)");
new Color("hsva(360,100,100,1.0)");
new Color([R, G, B, A]);
new Color(new Uint8Array([R, G, B, A]));
new Color(new Uint8ClampedArray([R, G, B, A]));
new Color(0xff0000);
```

## Color.prototype.toString

`Color#toString(hex:Boolean = false):String` は、色情報を `rgba(...)` 文字列か 16進数の色文字列 `#rrggbb` で返します。

rgba の a の値は toFixed(2) した値になります。つまり小数点2桁目を四捨五入した値になります。

```js
var color = new Color("red");

color.toString()     // -> "rgba(255,0,0,1.0)";
color.toString(true) // -> "#ff0000"
```

## Color.prototype.RGBA

`Color#RGBA:Uint8ClampedArray` は色情報をRGBAの配列で返します。  
それぞれの値は 0〜255 になります。

```js
var color = new Color("red");

color.RGBA // -> [255, 0, 0, 255] [R, G, B, A]
```

## Color.prototype.HSLA

`Color#HSLA:Float32Array` は、色情報をhslAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, l が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSLA // -> [0, 1, 0.5, 255] [h, s, l, A]
```

## Color.prototype.HSVA

`Color#HSVA:Float32Array` は、色情報をhsvAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, v が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSVA // -> [0, 1, 1, 255] [h, s, v, A]
```

## Color.prototype.YUVA

`Color#YUVA:Float32Array` は、色情報をyuvAの配列で返します。  
それぞれの値は y が0〜1, cb が -0.5〜+0.5, cr が -0.5〜+0.5, A が 0〜255 になります。

```js
var color = new Color("red");

color.YUVA // -> [0.29899999499320984, -0.16873599588871002, 0.5, 255] [y, cb, cr, A]
```


## Color.prototype.R

`Color#R:UINT8` は、赤を 0〜255 の値で返し、`Color#r:UINT8` は、0〜1 の値で返します。
Color.js が提供している API です。

- [new Color](#new-color)
- [Color#toString](#colorprototypetostring)
- [Color#RGBA](#colorprototypergba)
- [Color#HSLA](#colorprototypehsla)
- [Color#HSVA](#colorprototypehsva)
- [Color#YUVA](#colorprototypeyuva)
- [Color#R](#colorprototyper)
- [Color#G](#colorprototypeg)
- [Color#B](#colorprototypeb)
- [Color#A](#colorprototypeb)
- [Color#r](#colorprototyper)
- [Color#g](#colorprototypeg)
- [Color#b](#colorprototypeb)
- [Color#a](#colorprototypeb)

- [Color.RGBA_HSLA](#colorrgba_hsla)
- [Color.RGBA_HSVA](#colorrgba_hsva)
- [Color.RGBA_YUVA](#colorrgba_yuva)

- [Color.HSLA_RGBA](#colorhsla_rgba)
- [Color.HSVA_RGBA](#colorhsva_rgba)
- [Color.YUVA_RGBA](#coloryuva_rgba)

- [Color.reverse](#colorreverse)
- [Color.effect](#coloreffect)
- [Color.sepia](#colorsepia)
- [Color.gray](#colorgray)

## new Color

`var color = new Color(value:Color|String|NumberArray|Uint8Array|Uint8ClampedArray|UINT32 = 0x000000)` は新しい Color インスタンスを生成します。

value には色として有効な値を指定できます。値が無効な場合は、透明な黒(transparent)を指定されたとみなします。

```js
var R = 255;
var G = 128;
var B = 0;
var A = 128; // 0.5

new Color();
new Color(new Color("transparent")); // コピーコンストラクタ
new Color("red");
new Color("#ff0000");
new Color("rgb(255,0,0)");
new Color("rgba(255,0,0,1.0)");
new Color("hsl(360,100,100)");
new Color("hsla(360,100,100,1.0)");
new Color("hsv(360,100,100)");
new Color("hsva(360,100,100,1.0)");
new Color([R, G, B, A]);
new Color(new Uint8Array([R, G, B, A]));
new Color(new Uint8ClampedArray([R, G, B, A]));
new Color(0xff0000);
```

## Color.prototype.toString

`Color#toString(hex:Boolean = false):String` は、色情報を `rgba(...)` 文字列か 16進数の色文字列 `#rrggbb` で返します。

rgba の a の値は toFixed(2) した値になります。つまり小数点2桁目を四捨五入した値になります。

```js
var color = new Color("red");

color.toString()     // -> "rgba(255,0,0,1.0)";
color.toString(true) // -> "#ff0000"
```

## Color.prototype.RGBA

`Color#RGBA:Uint8ClampedArray` は色情報をRGBAの配列で返します。  
それぞれの値は 0〜255 になります。

```js
var color = new Color("red");

color.RGBA // -> [255, 0, 0, 255] [R, G, B, A]
```

## Color.prototype.HSLA

`Color#HSLA:Float32Array` は、色情報をhslAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, l が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSLA // -> [0, 1, 0.5, 255] [h, s, l, A]
```

## Color.prototype.HSVA

`Color#HSVA:Float32Array` は、色情報をhsvAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, v が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSVA // -> [0, 1, 1, 255] [h, s, v, A]
```

## Color.prototype.YUVA

`Color#YUVA:Float32Array` は、色情報をyuvAの配列で返します。  
それぞれの値は y が0〜1, cb が -0.5〜+0.5, cr が -0.5〜+0.5, A が 0〜255 になります。

```js
var color = new Color("red");

color.YUVA // -> [0.29899999499320984, -0.16873599588871002, 0.5, 255] [y, cb, cr, A]
```


## Color.prototype.R

`Color#R:UINT8` は、赤を 0〜255 の値で返し、`Color#r:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("red");

color.R // -> 255
color.r // -> 1
```

## Color.prototype.G

`Color#G:UINT8` は、緑を 0〜255 の値で返し、`Color#g:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("lime");

color.G // -> 255
color.g // -> 1
```

## Color.prototype.B

`Color#B:UINT8` は、青を 0〜255 の値で返し、`Color#b:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("blue");

color.B // -> 255
color.b // -> 1
```


## Color.RGBA_HSLA
## Color.HSLA_RGBA

`Color.RGBA_HSLA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, l, A>, ...]` の配列に変換します。

`Color.HSLA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- l は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSLA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 0.5, 0]

Color.HSLA_RGBA( Color.RGBA_HSLA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]
```

## Color.RGBA_HSVA
## Color.HSVA_RGBA

`Color.RGBA_HSVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, v, A>, ...]` の配列に変換します。

`Color.HSVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- v は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSVA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 1, 0]

Color.HSVA_RGBA( Color.RGBA_HSVA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]

```

## Color.RGBA_YUVA

`Color.RGBA_YUVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<y, cb, cr, A>, ...]` の配列に変換します。

`Color.YUVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- y は 0〜1 です
- cb は -0.5〜+0.5 です
- cr は -0.5〜+0.5 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_YUVA(pixelData)
// -> [1, 0, 0, 255,
       0, 0, 0, 255,
       0.29899999499320984, -0.16873599588871002, 0.5, 0]

Color.YUVA_RGBA( Color.RGBA_YUVA(pixelData) )
// -> [255, 255, 255, 255,
         0,    0,  0, 255,
       255,    0,  0,   0]
```

## Color.reverse

`Color.reverse(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B 成分それぞれを反転させた新しい配列を返します

反転後の配列は、R ^ 255, G ^ 255, B ^ 255 の結果になります。A の値はそのままです。

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.reverse(pixelData)
// -> [  0,   0,   0, 255,
       255, 255, 255, 255,
         0, 255, 255,   0]

```

## Color.effect

`Color.effect(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, hslA:NumberArray|Float32Array):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれを hslA で指定された値で変化させた新しい配列を返します

hslA には以下の値を指定できます

- h は -359〜+359 です
- s は -1〜+1 です
- l は -1〜+1 です
- A は -255〜+255 です


```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

var hslA = [180, 0.5, 0.5, 0.5]

Color.effect(pixelData, hslA)
// -> [255, 255, 255, 255,
        64, 191, 191, 255,
       255, 255, 255, 0]
```

## Color.sepia

`Color.sepia(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, cb:Number = -0.0911, cr:Number = 0.056):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをセピアカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.sepia(pixelData)
// -> [255, 253, 214, 255,
        20,   0,   0, 255,
        96,  74,  35,   0]
```


## Color.gray

`Color.gray(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをモノトーンカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.gray(pixelData)
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
         0,   0,   0,   0]
```



































```js
var color = new Color("red");

color.R // -> 255
color.r // -> 1
```

## Color.prototype.G

`Color#G:UINT8` は、緑を 0〜255 の値で返し、`Color#g:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("lime");

color.G // -> 255
color.g // -> 1
```

## Color.prototype.B

`Color#B:UINT8` は、青を 0〜255 の値で返し、`Color#b:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("blue");

color.B // -> 255
color.b // -> 1
```


## Color.RGBA_HSLA
## Color.HSLA_RGBA

`Color.RGBA_HSLA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, l, A>, ...]` の配列に変換します。

`Color.HSLA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- l は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSLA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 0.5, 0]

Color.HSLA_RGBA( Color.RGBA_HSLA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]
```

## Color.RGBA_HSVA
## Color.HSVA_RGBA

`Color.RGBA_HSVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, v, A>, ...]` の配列に変換します。

`Color.HSVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- v は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSVA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 1, 0]

Color.HSVA_RGBA( Color.RGBA_HSVA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]

```

## Color.RGBA_YUVA

`Color.RGBA_YUVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<y, cb, cr, A>, ...]` の配列に変換します。

`Color.YUVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- y は 0〜1 です
- cb は -0.5〜+0.5 です
- cr は -0.5〜+0.5 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_YUVA(pixelData)
// -> [1, 0, 0, 255,
       0, 0, 0, 255,
       0.29899999499320984, -0.16873599588871002, 0.5, 0]

Color.YUVA_RGBA( Color.RGBA_YUVA(pixelData) )
// -> [255, 255, 255, 255,
         0,    0,  0, 255,
       255,    0,  0,   0]
```

## Color.reverse

`Color.reverse(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B 成分それぞれを反転させた新しい配列を返します

反転後の配列は、R ^ 255, G ^ 255, B ^ 255 の結果になります。A の値はそのままです。

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.reverse(pixelData)
// -> [  0,   0,   0, 255,
       255, 255, 255, 255,
         0, 255, 255,   0]

```

## Color.effect

`Color.effect(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, hslA:NumberArray|Float32Array):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれを hslA で指定された値で変化させた新しい配列を返します

hslA には以下の値を指定できます

- h は -359〜+359 です
- s は -1〜+1 です
- l は -1〜+1 です
- A は -255〜+255 です


```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
Color.js が提供している API です。

- [new Color](#new-color)
- [Color#toString](#colorprototypetostring)
- [Color#RGBA](#colorprototypergba)
- [Color#HSLA](#colorprototypehsla)
- [Color#HSVA](#colorprototypehsva)
- [Color#YUVA](#colorprototypeyuva)
- [Color#R](#colorprototyper)
- [Color#G](#colorprototypeg)
- [Color#B](#colorprototypeb)
- [Color#A](#colorprototypeb)
- [Color#r](#colorprototyper)
- [Color#g](#colorprototypeg)
- [Color#b](#colorprototypeb)
- [Color#a](#colorprototypeb)

- [Color.RGBA_HSLA](#colorrgba_hsla)
- [Color.RGBA_HSVA](#colorrgba_hsva)
- [Color.RGBA_YUVA](#colorrgba_yuva)

- [Color.HSLA_RGBA](#colorhsla_rgba)
- [Color.HSVA_RGBA](#colorhsva_rgba)
- [Color.YUVA_RGBA](#coloryuva_rgba)

- [Color.reverse](#colorreverse)
- [Color.effect](#coloreffect)
- [Color.sepia](#colorsepia)
- [Color.gray](#colorgray)

## new Color

`var color = new Color(value:Color|String|NumberArray|Uint8Array|Uint8ClampedArray|UINT32 = 0x000000)` は新しい Color インスタンスを生成します。

value には色として有効な値を指定できます。値が無効な場合は、透明な黒(transparent)を指定されたとみなします。

```js
var R = 255;
var G = 128;
var B = 0;
var A = 128; // 0.5

new Color();
new Color(new Color("transparent")); // コピーコンストラクタ
new Color("red");
new Color("#ff0000");
new Color("rgb(255,0,0)");
new Color("rgba(255,0,0,1.0)");
new Color("hsl(360,100,100)");
new Color("hsla(360,100,100,1.0)");
new Color("hsv(360,100,100)");
new Color("hsva(360,100,100,1.0)");
new Color([R, G, B, A]);
new Color(new Uint8Array([R, G, B, A]));
new Color(new Uint8ClampedArray([R, G, B, A]));
new Color(0xff0000);
```

## Color.prototype.toString

`Color#toString(hex:Boolean = false):String` は、色情報を `rgba(...)` 文字列か 16進数の色文字列 `#rrggbb` で返します。

rgba の a の値は toFixed(2) した値になります。つまり小数点2桁目を四捨五入した値になります。

```js
var color = new Color("red");

color.toString()     // -> "rgba(255,0,0,1.0)";
color.toString(true) // -> "#ff0000"
```

## Color.prototype.RGBA

`Color#RGBA:Uint8ClampedArray` は色情報をRGBAの配列で返します。  
それぞれの値は 0〜255 になります。

```js
var color = new Color("red");

color.RGBA // -> [255, 0, 0, 255] [R, G, B, A]
```

## Color.prototype.HSLA

`Color#HSLA:Float32Array` は、色情報をhslAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, l が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSLA // -> [0, 1, 0.5, 255] [h, s, l, A]
```

## Color.prototype.HSVA

`Color#HSVA:Float32Array` は、色情報をhsvAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, v が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSVA // -> [0, 1, 1, 255] [h, s, v, A]
```

## Color.prototype.YUVA

`Color#YUVA:Float32Array` は、色情報をyuvAの配列で返します。  
それぞれの値は y が0〜1, cb が -0.5〜+0.5, cr が -0.5〜+0.5, A が 0〜255 になります。

```js
var color = new Color("red");

color.YUVA // -> [0.29899999499320984, -0.16873599588871002, 0.5, 255] [y, cb, cr, A]
```


## Color.prototype.R

`Color#R:UINT8` は、赤を 0〜255 の値で返し、`Color#r:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("red");

color.R // -> 255
color.r // -> 1
```

## Color.prototype.G

`Color#G:UINT8` は、緑を 0〜255 の値で返し、`Color#g:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("lime");

color.G // -> 255
color.g // -> 1
```

## Color.prototype.B

`Color#B:UINT8` は、青を 0〜255 の値で返し、`Color#b:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("blue");

color.B // -> 255
color.b // -> 1
```


## Color.RGBA_HSLA
## Color.HSLA_RGBA

`Color.RGBA_HSLA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, l, A>, ...]` の配列に変換します。

`Color.HSLA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- l は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSLA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 0.5, 0]

Color.HSLA_RGBA( Color.RGBA_HSLA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]
```

## Color.RGBA_HSVA
## Color.HSVA_RGBA

`Color.RGBA_HSVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, v, A>, ...]` の配列に変換します。

`Color.HSVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- v は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSVA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 1, 0]

Color.HSVA_RGBA( Color.RGBA_HSVA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]

```

## Color.RGBA_YUVA

`Color.RGBA_YUVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<y, cb, cr, A>, ...]` の配列に変換します。

`Color.YUVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- y は 0〜1 です
- cb は -0.5〜+0.5 です
- cr は -0.5〜+0.5 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_YUVA(pixelData)
// -> [1, 0, 0, 255,
       0, 0, 0, 255,
       0.29899999499320984, -0.16873599588871002, 0.5, 0]

Color.YUVA_RGBA( Color.RGBA_YUVA(pixelData) )
// -> [255, 255, 255, 255,
         0,    0,  0, 255,
       255,    0,  0,   0]
```

## Color.reverse

`Color.reverse(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B 成分それぞれを反転させた新しい配列を返します

反転後の配列は、R ^ 255, G ^ 255, B ^ 255 の結果になります。A の値はそのままです。

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.reverse(pixelData)
// -> [  0,   0,   0, 255,
       255, 255, 255, 255,
         0, 255, 255,   0]

```

## Color.effect

`Color.effect(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, hslA:NumberArray|Float32Array):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれを hslA で指定された値で変化させた新しい配列を返します

hslA には以下の値を指定できます

- h は -359〜+359 です
- s は -1〜+1 です
- l は -1〜+1 です
- A は -255〜+255 です


```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

var hslA = [180, 0.5, 0.5, 0.5]

Color.effect(pixelData, hslA)
// -> [255, 255, 255, 255,
        64, 191, 191, 255,
       255, 255, 255, 0]
```

## Color.sepia

`Color.sepia(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, cb:Number = -0.0911, cr:Number = 0.056):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをセピアカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.sepia(pixelData)
// -> [255, 253, 214, 255,
        20,   0,   0, 255,
        96,  74,  35,   0]
```


## Color.gray

`Color.gray(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをモノトーンカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.gray(pixelData)
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
         0,   0,   0,   0]
```


































                 255,   0,   0,   0]

var hslA = [180, 0.5, 0.5, 0.5]

Color.effect(pixelData, hslA)
// -> [255, 255, 255, 255,
        64, 191, 191, 255,
       255, 255, 255, 0]
```

## Color.sepia

`Color.sepia(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, cb:Number = -0.0911, cr:Number = 0.056):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをセピアカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.sepia(pixelData)
// -> [255, 253, 214, 255,
        20,   0,   0, 255,
        96,  74,  35,   0]
```


## Color.gray

`Color.gray(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをモノトーンカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.gray(pixelData)
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
         0,   0,   0,   0]
```





Color.js が提供している API です。

- [new Color](#new-color)
- [Color#toString](#colorprototypetostring)
- [Color#RGBA](#colorprototypergba)
- [Color#HSLA](#colorprototypehsla)
- [Color#HSVA](#colorprototypehsva)
- [Color#YUVA](#colorprototypeyuva)
- [Color#R](#colorprototyper)
- [Color#G](#colorprototypeg)
- [Color#B](#colorprototypeb)
- [Color#A](#colorprototypeb)
- [Color#r](#colorprototyper)
- [Color#g](#colorprototypeg)
- [Color#b](#colorprototypeb)
- [Color#a](#colorprototypeb)

- [Color.RGBA_HSLA](#colorrgba_hsla)
- [Color.RGBA_HSVA](#colorrgba_hsva)
- [Color.RGBA_YUVA](#colorrgba_yuva)

- [Color.HSLA_RGBA](#colorhsla_rgba)
- [Color.HSVA_RGBA](#colorhsva_rgba)
- [Color.YUVA_RGBA](#coloryuva_rgba)

- [Color.reverse](#colorreverse)
- [Color.effect](#coloreffect)
- [Color.sepia](#colorsepia)
- [Color.gray](#colorgray)

## new Color

`var color = new Color(value:Color|String|NumberArray|Uint8Array|Uint8ClampedArray|UINT32 = 0x000000)` は新しい Color インスタンスを生成します。

value には色として有効な値を指定できます。値が無効な場合は、透明な黒(transparent)を指定されたとみなします。

```js
var R = 255;
var G = 128;
var B = 0;
var A = 128; // 0.5

new Color();
new Color(new Color("transparent")); // コピーコンストラクタ
new Color("red");
new Color("#ff0000");
new Color("rgb(255,0,0)");
new Color("rgba(255,0,0,1.0)");
new Color("hsl(360,100,100)");
new Color("hsla(360,100,100,1.0)");
new Color("hsv(360,100,100)");
new Color("hsva(360,100,100,1.0)");
new Color([R, G, B, A]);
new Color(new Uint8Array([R, G, B, A]));
new Color(new Uint8ClampedArray([R, G, B, A]));
new Color(0xff0000);
```

## Color.prototype.toString

`Color#toString(hex:Boolean = false):String` は、色情報を `rgba(...)` 文字列か 16進数の色文字列 `#rrggbb` で返します。

rgba の a の値は toFixed(2) した値になります。つまり小数点2桁目を四捨五入した値になります。

```js
var color = new Color("red");

color.toString()     // -> "rgba(255,0,0,1.0)";
color.toString(true) // -> "#ff0000"
```

## Color.prototype.RGBA

`Color#RGBA:Uint8ClampedArray` は色情報をRGBAの配列で返します。  
それぞれの値は 0〜255 になります。

```js
var color = new Color("red");

color.RGBA // -> [255, 0, 0, 255] [R, G, B, A]
```

## Color.prototype.HSLA

`Color#HSLA:Float32Array` は、色情報をhslAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, l が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSLA // -> [0, 1, 0.5, 255] [h, s, l, A]
```

## Color.prototype.HSVA

`Color#HSVA:Float32Array` は、色情報をhsvAの配列で返します。  
それぞれの値は h が0〜359, s が 0〜1, v が 0〜1, A が 0〜255 になります。

```js
var color = new Color("red");

color.HSVA // -> [0, 1, 1, 255] [h, s, v, A]
```

## Color.prototype.YUVA

`Color#YUVA:Float32Array` は、色情報をyuvAの配列で返します。  
それぞれの値は y が0〜1, cb が -0.5〜+0.5, cr が -0.5〜+0.5, A が 0〜255 になります。

```js
var color = new Color("red");

color.YUVA // -> [0.29899999499320984, -0.16873599588871002, 0.5, 255] [y, cb, cr, A]
```


## Color.prototype.R

`Color#R:UINT8` は、赤を 0〜255 の値で返し、`Color#r:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("red");

color.R // -> 255
color.r // -> 1
```

## Color.prototype.G

`Color#G:UINT8` は、緑を 0〜255 の値で返し、`Color#g:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("lime");

color.G // -> 255
color.g // -> 1
```

## Color.prototype.B

`Color#B:UINT8` は、青を 0〜255 の値で返し、`Color#b:UINT8` は、0〜1 の値で返します。

```js
var color = new Color("blue");

color.B // -> 255
color.b // -> 1
```


## Color.RGBA_HSLA
## Color.HSLA_RGBA

`Color.RGBA_HSLA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, l, A>, ...]` の配列に変換します。

`Color.HSLA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- l は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSLA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 0.5, 0]

Color.HSLA_RGBA( Color.RGBA_HSLA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]
```

## Color.RGBA_HSVA
## Color.HSVA_RGBA

`Color.RGBA_HSVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<h, s, v, A>, ...]` の配列に変換します。

`Color.HSVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- h は 0〜359 です
- s は 0〜1 です
- v は 0〜1 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_HSVA(pixelData)
// -> [0, 0, 1, 255,
       0, 0, 0, 255,
       0, 1, 1, 0]

Color.HSVA_RGBA( Color.RGBA_HSVA(pixelData) )
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
       255,   0,   0,   0]

```

## Color.RGBA_YUVA

`Color.RGBA_YUVA(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Float32Array` は、
`[<R, G, B, A>, ...]` の配列で指定された色情報を
`[<y, cb, cr, A>, ...]` の配列に変換します。

`Color.YUVA_RGBA(pixelData:NumberArray|Float32Array):Uint8ClampedArray` は逆変換です。

- R,G,B,A は 0〜255 です
- y は 0〜1 です
- cb は -0.5〜+0.5 です
- cr は -0.5〜+0.5 です

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.RGBA_YUVA(pixelData)
// -> [1, 0, 0, 255,
       0, 0, 0, 255,
       0.29899999499320984, -0.16873599588871002, 0.5, 0]

Color.YUVA_RGBA( Color.RGBA_YUVA(pixelData) )
// -> [255, 255, 255, 255,
         0,    0,  0, 255,
       255,    0,  0,   0]
```

## Color.reverse

`Color.reverse(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B 成分それぞれを反転させた新しい配列を返します

反転後の配列は、R ^ 255, G ^ 255, B ^ 255 の結果になります。A の値はそのままです。

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.reverse(pixelData)
// -> [  0,   0,   0, 255,
       255, 255, 255, 255,
         0, 255, 255,   0]

```

## Color.effect

`Color.effect(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, hslA:NumberArray|Float32Array):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれを hslA で指定された値で変化させた新しい配列を返します

hslA には以下の値を指定できます

- h は -359〜+359 です
- s は -1〜+1 です
- l は -1〜+1 です
- A は -255〜+255 です


```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

var hslA = [180, 0.5, 0.5, 0.5]

Color.effect(pixelData, hslA)
// -> [255, 255, 255, 255,
        64, 191, 191, 255,
       255, 255, 255, 0]
```

## Color.sepia

`Color.sepia(pixelData:NumberArray|Uint8Array|Uint8ClampedArray, cb:Number = -0.0911, cr:Number = 0.056):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをセピアカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.sepia(pixelData)
// -> [255, 253, 214, 255,
        20,   0,   0, 255,
        96,  74,  35,   0]
```


## Color.gray

`Color.gray(pixelData:NumberArray|Uint8Array|Uint8ClampedArray):Uint8ClampedArray` は

`[<R, G, B, A>, ...]` の配列で指定された色情報の R, G, B, A 成分それぞれをモノトーンカラーに変化させた新しい配列を返します

```js
var pixelData = [255, 255, 255, 255,
                   0,   0,   0, 255,
                 255,   0,   0,   0]

Color.gray(pixelData)
// -> [255, 255, 255, 255,
         0,   0,   0, 255,
         0,   0,   0,   0]
```


