## 빠른 배포

그냥 `nw` 실행 파일과 `.nw` 확장자를 가진 압축 파일을 같은 폴더 내에 배치한 다음 배포하면 됩니다.

단, 맥은 틀립니다. 배포할 `.nw` 앱을 다음과 같이 넣고 이런 경로로 배치하면 됩니다.
`nwjs.app/Contents/Resources/app.nw`

다른 방법으로 패키지를 만들려면 아래를 읽으세요.

## 추가 파일 준비

The following sub-directories can be put in application's root directory:
다음 하위 폴더를 앱 디렉터리에 첨부할 수 있습니다.

* **node_modules** - 당신의 앱에 사용할 node.js 모듈 폴더
* **plugins** - NPAPI 플러그인들

`nwjc` 는 따로 배포할 필요 없습니다.

**주의사항**: `node_module` 에 들어간 node.js 모듈이 지원하는 플랫폼을 반드시 체크하세요. 예를 들면, `node-email-templates` 를 윈도우나 맥에서 `npm install` 을 통해 설치했다면, 파이썬이 해당 플랫폼에 설치되어 있는지 확인해야 합니다. 파이썬은 윈도우에 기본 설치되어 있지 않습니다. 특히 네이티브 모듈이 들어간 경우 (예:`socket.io`)는 각 플랫폼별로 가지고 있어야 합니다.

`npm install` 을 통해 설치하고 정의한 `package.json` 파일에서 정해진 플랫폼을 확인하고 정확하게 돌아가는 지 확인할 필요가 있습니다.

## 과정 1: 패키지 만들기

_패키지 시스템은 [LÖVE](https://love2d.org) 와 비슷한 방법을 따릅니다. 해당 [Wiki](https://love2d.org/wiki/Game_Distribution) 에 있는 방법을 이 앱에 맞춰 가이드를 제시합니다._

앱을 패키지하기 위해 `.nw` 파일로 zip 압축 시 다음 3가지 사항이 지켜져야 합니다.

* 반드시 `package.json` 파일이 있고 정의되어야 합니다. [매니페스트 형식](Manifest-format)을 참고하세요.
* `package.json` 파일은 반드시 앱 최상위 폴더에 위치되어야 합니다. 
* 파일 속 모든 파일 및 폴더는 대소문자를 구분합니다. 윈도우 이용자에게는 해당사항이 없으나, 맥 또는 리눅스는 대소문자를 구분하기 때문에 앱 안에서 지정된 경로가 정확하게 위치하고 가리키는지 확인해야 합니다.

이제 이렇게 만들어진 `.nw` 파일을 실행 파일로 만들어 보겠습니다.

### 윈도우즈

1. zip 파일을 만듭니다. (윈도우 XP 이상은 내장되어 있습니다.)
2. 앱에 필요한 모든 파일을 zip 파일 속에 넣고, 특히 `package.json` 파일은 앱의 최상위 폴더에 위치했는지 확인하시기 바랍니다. 그렇지 않을경우 앱이 동작하지 않습니다.
3. zip 파일을 `.nw` 확장자로 변경합니다. 컴퓨터에 따라 zip 파일 확장자가 숨겨질 수 있습니다. 이 경우에는 폴더 옵션에 "보기" 탭에 "알려진 파일 형식의 확장자 숨기기" 를 체크 해제하시기 바랍니다.

### 리눅스 및 맥

터미널을 활용합니다. 

1. 앱 디렉토리로 이동합니다. `cd ~/Projects/my_app`
2. 압축 명령어를 실행합니다. `zip -r ../${PWD##*/}.nw *`
3. 압축한 `.nw` 확장자를 가진 파일을 별도의 폴더로 끄집어 냅니다.
4. 참 쉽죠?

## 과정 2a: nw 실행 파일과 같이 앱 파일 놓기

* `package.nw` 파일로 변경한 다음 `nw` 실행 파일과 같은 곳에 옮길 수 있습니다.
* 아니면 실행 파일이 있는 폴더에 그냥 `package.json` 파일을 넣고 그 기준으로 앱을 통째로 위치시킬 수도 있습니다. 기본적으로 `nw` 실행 파일은 그냥 실행 시 같은 폴더 내에 있는 `package.json` 을 먼저 찾습니다.(맥에서는 `node-webkit.app` 패키지 안에 있는 최상위 폴더 넣어도 같은 효과입니다.) **이런 방법은 앱의 크기가 너무 클 때 추천하는 방법입니다.**
* [nodebob](https://github.com/geo8bit/nodebob) 을 통해 윈도우 환경에서 nw.js 앱 빌드를 자동화할 수 있습니다. 현재 버전은 0.1 이며, 윈도우 배치 스크립트 기반입니다.
* [node-webkit-builder](https://github.com/mllrsohn/node-webkit-builder) & [grunt-node-webkit-builder](https://github.com/mllrsohn/grunt-node-webkit-builder) 같은 nw.js 빌드 모듈을 사용하여 `grunt` 를 통해 크로스 플랫폼으로 앱을 배포하는 과정을 자동화할 수 있습니다. 이 모듈은 자동으로 빌드된 nw.js 바이너리를 먼저 받은 후, 압축을 풀어 배포할 폴더에 압축을 푼 후, 앱 폴더를 `app.nw` 으로 자동 압축을 걸어 배포할 폴더에 실행 파일과 같이 배치하게 될 것입니다.
* [Nuwk!](http://codeb.it/nuwk/) Nuwk! 모듈은 맥에서 nw.js 앱을 빌드하는 nw.js 기반의 손쉬운 환경을 제공합니다. 테스트와 빌드 과정을 단순화하고, 실행 패키지를 만들고, 아이콘을 첨부하여 앱을 배포하는 과정을 도와줄 겁니다. (아직 알파 단계입니다.)
* [generator-node-webkit](https://www.npmjs.org/package/generator-node-webkit) 모듈은 `yeoman` 을 이용하여 크로스 플랫폼으로 패키징을 도와주는 모듈입니다.
* [lein-node-webkit-builder](https://github.com/wilkerlucio/lein-node-webkit-build) 모듈은 `grunt-node-webkit-builder` 모듈과 비슷하지만, nw.js 바이너리를 자동으로 다운받고, 멀티 플랫폼으로 빌드하는 과정을 도와줄 것입니다. 하지만 이는 [Leiningen](http://leiningen.org/) 플러그인이 필요하며, [ClojureScript](https://github.com/clojure/clojurescript) 를 이용한 스크립팅에 최적화되어 있습니다.
* [Web2Executable](https://github.com/jyapayne/Web2Executable) 프로그램은 크로스 플랫폼으로 제공하는 오픈소스 GUI 앱 패키지 매니저입니다. 웹 앱을 단일 파일로 만들어 배포할 수 있도록 도와주고, 단순화할 수 있습니다. 맥과 리눅스는 기본적으로 동작하지만 윈도우는 [Pyside](https://pypi.python.org/pypi/PySide)가 필요합니다. 아직은 베타이기 때문에 참여와 피드백을 열렬히 환영하고 있습니다.
* [nwjs-shell-builder](https://github.com/Gisto/nwjs-shell-builder) - nwjs 쉘 스크립트 기반 빌드 툴입니다. 이 스크립트는 빌드 과정을 생성하고, 각 플랫폼별 nw.js 바이너리를 소스 폴더에 다운받아 크로스 플랫폼 배포를 도와줍니다.

## 과정 2b: 또다른 방법 - .nw 파일 외의 방법으로 실행 파일 만들기

많은 사람들이 최종 사용자에게 앱을 쉽게 실행하는 데 집중하고 있을 겁니다. 이해합니다. 사용자에게 `.nw` 파일만 딸랑 던지면 아무래도 사용자에겐 `nw.js` 런타임이 압축 푼 상태로 필요하겠죠. 하지만 `nw.js` 파일에 앱 `.nw` 파일을 합쳐서 실행 파일을 만드는 방법이 있습니다.

일반적으로 `.nw` 파일을 제공하고, 선택사항으로 합쳐진 실행 파일을 각 플랫폼에 제공하는 것이 간편합니다.

아래 두가지 사항을 반드시 체크하세요.

* 최종 실행 파일은 단일 실행 파일이 될 수 없습니다. 반드시 함께 있는 DLL 파일을 같이 배포해야 합니다.
* 합쳐진다 해도 여전히 앱 내용을 `WinZip` 같은 압축 관리 프로그램으로 볼 수 있습니다.

### 윈도우즈

윈도우 명령 프롬프트에서 이 명령어를 사용하면 됩니다: 

    copy /b nw.exe+app.nw app.exe 

Then, all you have to do is zip app.exe and required DLLs, and distribute them. Yes; this does mean that the app will have a private copy of `node-webkit`, but there's nothing wrong with that. It also means that you will have to create one package for each platform you would like to support, or simply offer the `.nw` alone for the other platforms. 
그리고 app.exe 과 필요한 DLL 파일을 압축하여 배포하면 됩니다. 예. 이렇게 하면 `nw.js` 의 독잔적 배포가 되겠죠. 하지만 그건 상관하지 않습니다. 이렇게 한다는 것은 각 플랫폼에 하나의 패키지를 배포하거나, 간단하게 `.nw` 파일만 딸랑 배포할 수 있으니까요.

그리고 반드시 `nw.pak` 파일이 `app.exe` 파일과 같이 배포되어야 합니다.

**중요 사항**: 만약 네이티브 모듈을 사용한다면 배포한 `.exe` 파일이 반드시 `nw.exe` 파일이어야 합니다. 이는 [node.js 모듈 사용](https://github.com/rogerwang/node-webkit/wiki/Using-Node-modules)에 기재되어 있습니다. 자세한 사항은 이슈 [#199](https://github.com/rogerwang/node-webkit/issues/199) 를 참조하세요.

### 리눅스 

On Linux, it's similar: 

    cat /usr/bin/nw app.nw > app && chmod +x app 

Then, you'll have to make a package for various packaging systems with dependencies as the `node-webkit` package. Were you to make a .deb package this way, for instance, the user would not have to install the `node-webkit` package separately. 

And please note that the `nw.pak` file must also be in the same directory with the `app` file, otherwise you would expect blank page for some features.

Eventually, we will provide scripts which do this automatically for various package systems. You'll have to figure it out yourself until then. 

### Mac OS X 

_Following guides apply to node-webkit >= 0.2.4_

On OS X, the `node-webkit.app` is a directory that can be easily changed. To make node-webkit automatically open your app, you need to put your app file under `Contents/Resources` and name it `app.nw`. The bonus over other platforms is that `app.nw` does not need to be a zip file, if you want to speed up startup, you can make `app.nw` your app's directory.

And you need to modify following files to make a real distribution of yours:

* `Contents/Resources/nw.icns`: icon of your app.
* `Contents/Info.plist`: the apple package description file.

About the `Info.plist` file, you can view [Implementing Cocoa's Standard About Panel](http://cocoadevcentral.com/articles/000071.php) on how this file will influence your app and what fields you should modify.

## Which files should be shipped?

**Starting from v0.10.0, `icudtl.dat` need to be shipped on all the 3 platforms, and `icudt.dll` is not needed anymore.**

Apart from the binary files, there're some other files you should also ship, see instructions for different platforms below. 

And since the binary is based on Chromium, multiple open source license notices are needed including the MIT License, the LGPL, the BSD, the Ms-PL and an MPL/GPL/LGPL tri-license. _(This doesn't apply to your code and you don't have to open source your code)_

### Windows

The `nw.pak` and `icudt.dll` must be shipped along with `nw.exe`, the former one contains important javascript lib files, and the latter one is a important network library.

`ffmpegsumo.dll` are media library, if you want to use `<video>` and `<audio>` tag, or other media related features, you should ship it.

`libEGL.dll` and `libGLESv2.dll` are used for WebGL and GPU acceleration, you had better ship them. And `D3DCompiler_43.dll` and `d3dx9_43.dll` as well if you want to make sure WebGL works on more hardware. These 2 files are from DirectX redistributable.

### Linux

`nw.pak` must be shipped with `nw`. If you want media features, also ship `libffmpeg.so`.

### Mac OS X

Just ship the `node-webkit.app` would be fine, you don't need to care for other things.

## An alternative way to make an executable file in Windows

After packaging `app.nw` into `nw.exe` in the above way, you still have to ship `app.exe` with `nw.pak` and some `*.dll` files to the end users. It's still possible to improve the result.

[Enigma Virtual Box](http://enigmaprotector.com/en/aboutvb.html) is a software that 'enables application files and registry to be consolidated in a single executable file'. It's [free](http://forum.enigmaprotector.com/viewtopic.php?f=20&t=5334) for personal and commercial use. 

__Attention__! "Enigma Virtual Box" and all accompanying files are licensed "AS IS" without warranties as to performance or merchantability or any other warranties whether expressed or implied. __You use this way at your own risk!__ There may or may not be some issues with the program generated.

1. [Download](http://enigmaprotector.com/assets/files/enigmavb.exe) and install the software. 
2. Open 'Enigma Virtual Box' from start menu or the program folder.
3. Browse and choose the `app.exe` main program file in the `Enter Input File Name` blank.
4. Drag (or use the 'add' button to select and add) all the other `*.dll` files and `nw.pak` into the 'Files' blank. When the 'Select Folder' panel alerts, choose '%DEFAULT FOLDER' (the default value in fact) and press 'OK' button.
5. Press 'File Options', choose 'Compress Files', and 'OK' if you like.
6. Some other configures if you know what you are doing.
7. Press the big 'Process' button in the main panel.
8. After all things done, you can press 'Close' and exit Enigma Virtual Box.
9. There should be a new `app_boxed.exe` in the program folder now.

Now you can move and distribute the single `app_boxed.exe` to anywhere, without any `nw.pak` and `*.dll` files.

Alternatively, for batch bundling, there is also a small Node integration module 
[enigmavirtualbox](https://www.npmjs.org/package/enigmavirtualbox). It
even automatically downloads and locally unpacks the Enigma Virtual Box
distribution. For this, install Node and NPM and run in your Windows
terminal:

1. `npm install -g enigmavirtualbox`
2. `enigmavirtualbox gen app.evp app_boxed.exe app.exe nw.pak icudtl.dat ffmpegsumo.dll libEGL.dll libGLESv2.dll` (generate configuration)
3. `enigmavirtualbox gui app.evp` (optionally post-edit configuration)
4. `enigmavirtualbox cli app.evp` (execute bundling process in batch)

The generated configuration file `app.evp` can be stored so you
can repeat step (4) arbitrary times.

## Setup on Windows

Instead of packaging your app in one exe file, you can create a setup which contains all necessary files. A free software for easily creating setups is Inno Setup: http://www.jrsoftware.org/isinfo.php

An example for a setup configuration can be found here: https://github.com/SSilence/sum/blob/master/setup.iss