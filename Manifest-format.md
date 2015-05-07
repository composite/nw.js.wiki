모든 앱 패키지에는 반드시 `package.json` 라는 파일이 들어가 있어야 합니다. 이는 `nw.js`가 앱을 어떻게 컨트롤 하고 브라우징을 처리하는지 전달하는 요소가 됩니다.

## 빠른 시작

```json
{
  "main": "index.html",
  "name": "nw-demo",
  "description": "demo app of node-webkit",
  "version": "0.1.0",
  "keywords": [ "demo", "node-webkit" ],
  "window": {
    "title": "node-webkit demo",
    "icon": "link.png",
    "toolbar": true,
    "frame": false,
    "width": 800,
    "height": 500,
    "position": "mouse",
    "min_width": 400,
    "min_height": 200,
    "max_width": 800,
    "max_height": 600
  },
  "webkit": {
    "plugin": true
  }
}
```

## 기본 형식

`package.json` 파일의 형식은 [JSON](http://www.json.org/) 형식을 따라야 합니다.

## 필수 항목

각 패키지에는 아래 항목에 패키지 설명 파일에 반드시 들어가야 합니다.

### main
*(string)* `nw.js`가 시작시 먼저 표시할 페이지를 정의합니다.

여기에 URL 주소를 입력하거나 그냥 파일 이름(`index.html` 등)을 입력하거나, 아니면 경로를 입력하면 됩니다. (상대 경로 지정 시 기준은 `package.json` 파일입니다.)


반드시 참고해야 할 사항이 있다면, 파일이름 이후에 파라미터가 들어가면(`index.html?foo=bar` 등) 안됩니다. 이유는 URL 방식이 아닐 경우 순수 파일 경로로 지정하게 되기 때문입니다. (예를 들면, `index.html?foo=bar/baz` 경로는 named `index.html?foo=bar` 디렉터리의 `baz` 파일로 간주됩니다.) 이로 인해 뜻하지 않은 경로 설정이 될 수도 있습니다. 만약 내부 경로에 파라미터를 보내고 싶다면, [앱 프로토콜](App protocol) 을 이용한 URL 방식으로 정의하세요.

### name 
*(string)* 패키지를 식별할 이름입니다. 반드시 유일해야 하며, 소문자와 숫자로 공백이 없어야 합니다. ".", "_", "-" 문자도 들어갈 수 있으며 이 외 문자는 무시됩니다.

`name` 항목은 반드시 `nw.js` 로부터 전역으로 유일해야 앱 데이터가 `name` 항목 폴더로 중복 없이 저장됩니다.

## 기능 조정 항목

Following fields control which features `node-webkit` should provide and how `node-webkit` should open the main window.
해당 항목들은 `nw.js` 에서 메인 윈도우를 제어하는 방법을 제공하는 항목들입니다.

### nodejs
*(boolean)* `nodejs` 항목을 `false` 로 지정 시 앱 내에 `node.js` 기능을 제거합니다.

### node-main
_v0.3.1 부터 지원_

*(string)* `node.js` 스크립트 파일을 지정합니다. 이는 Node 컨텍스트 상에서 최초로 실행됩니다. 이 스크립트는 보통 `node.js` 바이너리와 같은 런타임 환경에서 동작되는데, v0.3.3 부터는 윈도우 초기화 전에 스크립트가 실행됩니다. 자세한 내용은 [여기](node-main)를 참고하세요. 

### single-instance
*(boolean)* by default node-webkit only allows one instance of your app if your app is a standalone package (packaged with instructions of [[How to package and distribute your apps]]), if you want to allow multiple instances of your app running at the same time, specify this to `false`.  
Starting from v0.10.0-rc1, it's also effective if your application is started from unpacked folders.

### window
*(object)* controls how the main window looks, see [_Window Subfields_](#window-subfields) below.

### webkit
*(object)* controls what features of WebKit should be on/off, see [_WebKit Subfields_](#webkit-subfields) below.

### user-agent
_since v0.3.7_

*(string)* Override the `User-Agent` header in HTTP requests made from the application.
The following placeholders are available:

* `%name`: replaced by the `name` field in the manifest.
* `%ver`: replaced by the `version` field in the manifest, if available.
* `%nwver`: replaced by the version of node-webkit.
* `%webkit_ver`: replaced by the version of WebKit engine.
* `%osinfo`: replaced by the OS and CPU information you would see in browser's user agent string.

### node-remote
_since v0.3.7_

*(string)* Enable calling Node in remote pages. The value controls for which sites this feature should be turned on. The format is the same with the "proxy bypass rules" of the browser:

It's a rule set, which rules are separated by `,` or `;`. Each rule can be any of the following:

```CPP
  // (1) [ URL_SCHEME "://" ] HOSTNAME_PATTERN [ ":" <port> ]
  //
  //   Match all hostnames that match the pattern HOSTNAME_PATTERN.
  //
  //   Examples:
  //     "foobar.com", "*foobar.com", "*.foobar.com", "*foobar.com:99",
  //     "https://x.*.y.com:99"
  //
  // (2) "." HOSTNAME_SUFFIX_PATTERN [ ":" PORT ]
  //
  //   Match a particular domain suffix.
  //
  //   Examples:
  //     ".google.com", ".com", "http://.google.com"
  //
  // (3) [ SCHEME "://" ] IP_LITERAL [ ":" PORT ]
  //
  //   Match URLs which are IP address literals.
  //
  //   Conceptually this is the similar to (1), but with special cases
  //   to handle IP literal canonicalization. For example matching
  //   on "[0:0:0::1]" would be the same as matching on "[::1]" since
  //   the IPv6 canonicalization is done internally.
  //
  //   Examples:
  //     "127.0.1", "[0:0::1]", "[::1]", "http://[::1]:99"
  //
  // (4)  IP_LITERAL "/" PREFIX_LENGHT_IN_BITS
  //
  //   Match any URL that is to an IP literal that falls between the
  //   given range. IP range is specified using CIDR notation.
  //
  //   Examples:
  //     "192.168.1.1/16", "fefe:13::abc/33".
  //
  // (5)  "<local>"
  //
  //   Match local addresses. The meaning of "<local>" is whether the
  //   host matches one of: "127.0.0.1", "::1", "localhost".
```
### chromium-args
_since v0.4.0_

*(string)* Specify chromium (content shell) command line arguments. It will be useful if you want to distribute the app with some custom chromium args. For example, if you want to disable the GPU accelerated video display, just add `"chromium-args" : "--disable-accelerated-video"`. If you want to add multiple arguments, separate each two arguments by space. This field can take a number of flags in one argument as well, via enclosing them in single quotation marks.

A list of Chromium's command line arguments is available at 
http://peter.sh/experiments/chromium-command-line-switches/

### js-flags
_since v0.4.1_

*(string)* Specify the flags passed to JS engine(v8). e.g. turn on Harmony Proxies and Collections feature:

```json
{
  "name": "nw-demo",
  "main": "index.html",
  "js-flags": "--harmony_proxies --harmony_collections"
}
```
### inject-js-start / inject-js-end
_since v0.9.0 and v0.8.5_

*(string)* a local filename, relative to the application path, used to specify a JavaScript file to inject to the window. `inject-js-start`: The injecting JavaScript code is to be executed after any files from css, but before any other DOM is constructed or any other script is run; `inject-js-end`: The injecting JavaScript code is to be executed after the document object is loaded, before `onload` event is fired. This is mainly to be used as an option of `Window.open()` to inject JS in a new window. 

### additional_trust_anchors
_since v0.11.1_  

containing a list of PEM-encoded certificates (i.e. `"-----BEGIN CERTIFICATE-----\n...certificate data...\n-----END CERTIFICATE-----\n"`).  
These certificates are used as additional root certificates for validation, to allow connecting to services using a self-signed certificate or certificates issued by custom CAs.

### snapshot
_since v0.4.2_

*(string)* Specify the path to the snapshot file to be loaded with the application. The snapshot file contains compiled code of your application. See [[Protect JavaScript source code with v8 snapshot]].

### dom_storage_quota
_since v0.6.1_

*(int)* Number of mega bytes for the quota of the DOM storage. The suggestion is to put double the value you want.

### no-edit-menu
_since v0.7.3_

*(boolean)* whether the default `Edit` menu should be disabled on Mac OS X. The default value is `false`. Only effective on Mac OS X. **This is a workaround for a feature request and is expected to be replaced by something else soon**

## Window Subfields

### title
*(string)* the default title of window created by node-webkit, it's very useful if you want to show your own title when the app is starting.

### width/height
*(int)* the initial width/height of the main window.

### toolbar
*(boolean)* should the navigation toolbar be showed.

### icon
*(string)* path to window's icon

### position
*(string)* be `null` or `center` or `mouse`, controls where window will be put

### min_width/min_height
*(int)* minimum width/height of window

### max_width/max_height
*(int)* maximum width/height of window

### as_desktop
*(boolean)* show as desktop background window under X11 environment

### resizable
*(boolean)* whether window is resizable _(available after node-webkit v0.3.0)_

### always-on-top
_since v0.3.4_

*(boolean)* whether the window should always stay on top of other windows.

### visible-on-all-workspaces
_since v0.11.3_

*(boolean)* whether the window should be visible on all workspaces simultaneously (on platforms that support multiple workspaces, currently Mac OS X and Linux).

### fullscreen
_since v0.3.0_

*(boolean)* whether window is fullscreen

### show_in_taskbar
_since v0.9.2_

*(boolean)* whether the window is shown in taskbar or dock. The default is `true`. 

### frame
_since v0.3.0_

*(boolean)* specify it to `false` to make the window frameless 

### show
_since v0.3.0_

*(boolean)* specify it to `false` if you want your app to be hidden on startup 

### kiosk
_since v0.3.1_

*(boolean)* whether to use `Kiosk` mode. In `Kiosk` mode, the app will be fullscreen and try to prevent users from leaving the app, so you should remember to provide a way in app to leave `Kiosk` mode. This mode is mainly used for presentation on public displays

### transparent
_since v0.11.2_

*(boolean)* whether to turn on transparent window mode. The default is `false`.   

_control the transparency with rgba background value in CSS. Use command line argument `--disable-transparency` to disable this feature completely. There is experimental support for "click-through" on the transparent region: add `--disable-gpu` argument to the command line. See the discussion here: https://github.com/rogerwang/node-webkit/issues/132 _

## WebKit Subfields

_The following fields require node-webkit >= v0.3.0._

### plugin
*(boolean)* whether to load external browser plugins like Flash, default to false.

### java
*(boolean)* whether to load Java applets, default to false.

### page-cache

*(boolean)* whether to enable page cache, default to false.

## Other Fields

The [Packages/1.0](http://wiki.commonjs.org/wiki/Packages/1.0) standard specifies many other fields `package.json` should provide. currently we don't make use of them, but you provide them still.

### description 
a brief description of the package. By convention, the first sentence (up to the first ". ") should be usable as a package title in listings. 

### version 
a version string conforming to the [Semantic Versioning requirements](http://semver.org/). 

### keywords 
an Array of string keywords to assist users searching for the package in catalogs. 

### maintainers 
Array of maintainers of the package. Each maintainer is a hash which must have a "name" property and may optionally provide "email" and "web" properties. For example: 

````
"maintainers":[ {
   "name": "Bill Bloggs",
   "email": "billblogs@bblogmedia.com",
   "web": "http://www.bblogmedia.com",
}]
````

### contributors 
an Array of hashes each containing the details of a contributor. Format is the same as for author. By convention, the first contributor is the original author of the package. 

### bugs 
URL for submitting bugs. Can be mailto or http. 

### licenses 
array of licenses under which the package is provided. Each license is a hash with a "type" property specifying the type of license and a url property linking to the actual text. If the license is one of the official open source licenses the official license name or its abbreviation may be explicated with the "type" property. If an abbreviation is provided (in parentheses), the abbreviation must be used. 

````
"licenses": [
   {
       "type": "GPLv2",
       "url": "http://www.example.com/licenses/gpl.html",
   }
]
````

### repositories 
Array of repositories where the package can be located. Each repository is a hash with properties for the "type" and "url" location of the repository to clone/checkout the package. A "path" property may also be specified to locate the package in the repository if it does not reside at the root. For example: 

````
"repositories": [
       {
            "type": "git", 
            "url": "http://github.com/example.git",
            "path": "packages/mypackage"
       }
]
````