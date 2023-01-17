# Minimalistic Desktop

![GitHub](https://img.shields.io/github/license/Astrogamer54/minimalistic-desktop)
![GitHub release (latest by date)](https://img.shields.io/github/v/release/Astrogamer54/minimalistic-desktop)
![GitHub issues](https://img.shields.io/github/issues-raw/Astrogamer54/minimalistic-desktop)
![minimalistic desktop beta](https://user-images.githubusercontent.com/78519393/210684522-f8c8d1fe-a0e0-416f-a84d-987241c2f572.gif)

# Config

Lively Wallpaper:
**Use Config in Lively Wallpaper Customization**

![image](https://user-images.githubusercontent.com/78519393/211221219-3283be94-e23b-4cef-94bf-9c15ac4bc887.png)

Other:

Original Config (`index.js`):

```js
// CONFIG
let api = 'PUT OPENWEATHERMAP API KEY HERE'
let numImg = 1 // How Many Images You Put
let wallpaperType = 1 // 0 = random local, 1 = random online
let milTime = true;
let celsius = false;
let showSec = true;
let showAMPM = false;
let showLyrics = true;
let syncOffset = 1;
let backgroundBlur = 5;
let middleAlign = true;
// END CONFIG
```

## Use Local Images

In `/Resources` put your images in `.jpg` format labeled from 1 - <no. of imgs>

Ex:

```text
1.jpg
2.jpg
3.jpg
```

In `index.js` at the top of the file. set `numImg` to how many images you put and `wallpaperType` to 0

# Credits

Lyrics API: [`NetEase`](https://music.xianqiao.wang/neteaseapiv2)

LRC Parser: <https://github.com/anhthii/lrc-parser>