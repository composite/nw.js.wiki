_Window API 기능은 node-webkit v0.3.0 이상이 필요합니다._

`Window` 객체는 DOM의 `window` 객체를 대체합니다. 이 객체를 통해 확장하거나 window 이벤트를 제공받을 수 있습니다.

모든 `Window` 객체는 [EventEmitter](http://nodejs.org/api/events.html#events_class_events_eventemitter) 클래스에 상속되어 `Window.on(...)` 메소드를 통하여 네이티브 윈도우 이벤트를 응답받을 수 있습니다.

## 시놉시스

```javascript
// native UI library 를 불러옵니다.
var gui = require('nw.gui'); //또는 global.window.nwDispatcher.requireNwGui() (see https://github.com/rogerwang/node-webkit/issues/707)

// 현재 윈도우 객체를 받습니다.
var win = gui.Window.get();

// 윈도우 최소화 이벤트를 받습니다.
win.on('minimize', function() {
  console.log('Window is minimized');
});

// 윈도우를 최소화합니다.
win.minimize();

// 최소화 이벤트를 끊습니다.
win.removeAllListeners('minimize');

// 새 윈도우를 받은 후 윈도우 객체를 받습니다.
var new_win = gui.Window.open('https://github.com');

// 윈도우의 `focus` 이벤트를 받습니다.
new_win.on('focus', function() {
  console.log('New window is focused');
});

```

## 레퍼런스

### get([window_object])

`window_object`를 지정하지 않으면 현재 윈도우의 `Window` 객체를 받으며, 그 외에는 `window_object`의 `Window` 객체를 받습니다.

```javascript
// 현재 윈도우 객체를 받습니다.
var win = gui.Window.get();

// 새 윈도우를 만들고 윈도우 객체를 받습니다.
var new_win = gui.Window.open('https://github.com');
```

### open(url[, options])

`url` 인터넷 주소를 통한 새 창을 생성하여 불러옵니다. 여기서 두번째 인자인 `options`을 지정할 수 있는데, 모든 윈도우의 하위 필드는 [매니페스트 형식](Manifest-format)을 따릅니다. v0.4.0 부터는 하위 필드에 `new-instance` 부울 인자를 지정할 수 있고, 지정하면 새 인스턴스가 생성됩니다. 그리고 v0.9.0 과 0.8.5 에서는 `inject-js-start` 와 `inject-js-end` 필드를 통해 자바스크립트 파일을 주입할 수 있습니다. [매니페스트 형식](Manifest-format)을 참조하세요. 

v0.7.3 부터는 윈도우가 열릴 경우 포커스되지 않는 상태가 기본값입니다. 이는 각 플랫폼에 예기치 않은 상황에 대비하기 위한 것입니다. 만약 포커스된 상태를 원한다면 `options` 필드상 `focus` 필드에 `true` 를 주면 됩니다. 

```javascript
var win = gui.Window.open('https://github.com', {
  position: 'center',
  width: 901,
  height: 127
});
```

### Window.window

네이티브 윈도우 객체로부터 DOM의 `window` 객체를 **받습**니다.

### Window.x/Window.y

화면의 가로/세로 위치를 **받거나 설정**합니다.

### Window.width/Window.height

윈도우 크기를 **받거나 설정**합니다.

### Window.title

윈도우 제목 표시줄에 있는 제목을 **받거나 설정**합니다.

### Window.menu
윈도우 메뉴바를 **받거나 설정**합니다. 메뉴바를 설정하는 방법은 [메뉴](Menu) 기능을 참조하세요.

### Window.isFullscreen

_v0.3.5 부터 지원_

풀스크린 여부를 **받거나 설정**합니다.

### Window.isTransparent  
_v0.11.2 부터 지원_  

창의 투명 여부를 **받습니다**.

### Window.isKioskMode

_since v0.3.5_

키오스크 모드 활성화 여부를 **받거나 설정**합니다.

### Window.zoomLevel
_since v0.4.1_

확대 비율을 **받거나 설정**합니다. `0`은 기본 비율이며, 양수를 통해 확대 비율, 음수를 통해 축소 비율을 설정할 수 있습니다.

### Window.moveTo(x, y)

지정된 윈도우의 가로와 세로 위치를 스크린 기준에서 이동합니다.

### Window.moveBy(x, y)

지정된 윈도우의 가로와 세로 위치를 기존 위치 기준에서 이동합니다.

### Window.resizeTo(width, height)

지정된 윈도우의 가로와 세로 크기를 스크린 기준에서 변경합니다.

### Window.resizeBy(width, height)

지정된 윈도우의 가로와 세로 크기를 기존 크기에서 변경합니다.

### Window.focus()

윈도우를 최상위로 보이게 합니다.

### Window.blur()

윈도우를 뒤로 뺍니다. 이는 다른 윈도우 포커스를 부여할 때 유용합니다. 몇몇 플랫폼은 이 개념이 없을 수 있습니다.

### Window.show()

윈도우가 보이지 않을 경우 보이게 합니다. 몇몇 플랫폼에서 포커스되지 않으면 보이게 할 수 없으므로 `focus` 먼저 실행하는 것이 좋습니다. 

`show(false)` 이렇게 호출하면 `hide()` 메소드와 동일한 효과가 나타납니다.

### Window.hide()

Hide the window. Users will not be able to find the window if it's hidden.
윈도우를 숨깁니다. 사용자는 해당 윈도우 화면을 찾을 수 없습니다.

### Window.close([force])

현재 윈도우를 닫습니다. 이 때, `Window` 객체의 `close` 이벤트를 통해 막을 수 있습니다. 단, `force` 가 `true`일 경우 이벤트 호출 없이 닫게 됩니다.

`close` 를 그냥 호출하여 정말로 닫을 것인지 묻고, `close(true)` 를 호출하여 정말로 닫도록 하는 방식에 유용합니다.

```javascript
win.on('close', function() {
  this.hide(); // 이미 닫았다는 효과를 부여
  console.log("We're closing...");
  this.close(true);
});

win.close();
```

### Window.reload()

_node-webkit v0.3.5 부터 지원_

현재 윈도우를 새로고칩니다.

### Window.reloadDev()
_0.4.0 부터 지원_  
현재 페이지를 새로운 렌더러 프로세스로 활성화하여 새로고칩니다. 툴바 상단 오른쪽의 새로고침 버튼 역할과 동일합니다.

### Window.reloadIgnoringCache()

node-webkit v0.3.5 부터 지원_

일반 새로고침과는 달리 캐시를 사용하지 않습니다. ("shift-reload" 로 알려짐).

### Window.maximize()

윈도우와 GTK 에서는 최대화 역할을 수행하고, Mac OS X 에서는 윈도우를 확대합니다.

### Window.unmaximize()

최대화한 윈도우를 초기상태로 되돌립니다.

### Window.minimize()

보통 최소화와 동일합니다. Mac OS X 는 보통 지니 램프 애니메이션으로 최소화하는 효과를 가질 겁니다.

### Window.restore()

Restore window to previous state after the window is minimized, e.g. the reverse of `minimize()`. It's not named `unminimize` since `restore` is already used commonly on Window.


### Window.enterFullscreen()

Make the window fullscreen. This function is different with HTML5 FullScreen API, which can make part of the page fullscreen, `Window.enterFullscreen()` will only fullscreen the whole window.

### Window.leaveFullscreen()

Leave the fullscreen mode.

### Window.toggleFullscreen()

_Requires node-webkit >= v0.3.5_

Toggle the fullscreen mode.

### Window.enterKioskMode()

_Requires node-webkit >= v0.3.1_

Enter the Kiosk mode. In Kiosk mode, the app will be fullscreen and try to prevent users from leaving the app, so you should remember to provide a way in app to leave Kiosk mode. This mode is mainly used for presentation on public displays.

### Window.leaveKioskMode()

_Requires node-webkit >= v0.3.1_

Leave the Kiosk mode.

### Window.toggleKioskMode()

_Requires node-webkit >= v0.3.5_

Toggle the kiosk mode.

### Window.setTransparent(transparent)  
_since v0.11.2_  
turn on/off the transparency support, more info https://github.com/rogerwang/node-webkit/wiki/Transparency

### Window.showDevTools([id | iframe, headless])

Open the devtools to inspect the window.

The optional `id` argument is supported since v0.6.0. It should be the value of `id` attribute of any `iframe` element in the window. It can be used to limit the devtools window to inspect only the iframe. If `id` is empty string, this feature is not effective.

The optional `headless` argument is supported since v0.6.0. When it is `true`, the Devtools window will not be opened. Instead, a `devtools-opened` will be sent to the `Window` object after Devtools is ready.

The optional `iframe` argument is supported since v0.7.2. It should be the iframe object. And it serves the same purpose with the `id` argument.

For more information, please read [[Devtools Jail Feature]].

Since v0.8.1, this function returns a `Window` object when `headless` is `false`, so the devtools Window can be manipulated. Note that the events on this object is not working yet.

### Window.closeDevTools()

_since v0.7.3_

Close the devtools window.

### Window.isDevToolsOpen()

_since v0.8.0_

Query the status of devtools window. *Note: This will always return false if the `headless` option was  `true` when calling `showDevTools()`*

### Window.setMaximumSize(width, height)

Set window's maximum size.

### Window.setMinimumSize(width, height)

Set window's minimum size.

### Window.setResizable(Boolean resizable)

Set whether window is resizable.

### Window.setAlwaysOnTop(Boolean top)

_Requires node-webkit >= v0.3.4_

Sets the widget to be on top of all other windows in the windowing system.

### Window.setVisibleOnAllWorkspaces(Boolean)

_since v0.11.3_

For platforms that support multiple workspaces (currently Mac OS X and Linux), this allows node-webkit windows to be visible on all workspaces simultaneously.

For example usage see [visible_on_all_workspaces manual test](https://github.com/rogerwang/node-webkit/tree/0d9a0319b49c665c88d69ee6b1093bb1ff8f4915/tests/manual_tests/visible_on_all_workspaces).

For further information see https://github.com/rogerwang/node-webkit/issues/2523.

### Window.canSetVisibleOnAllWorkspaces()

_since v0.11.3_

Returns a a boolean indicating if the platform (currently Mac OS X and Linux) support Window API object method `setVisibleOnAllWorkspace(Boolean)`.

### Window.setPosition(String position)

Shortcut to move window to specified `position`. Currently only `center` is supported on all platforms, which will put window in the middle of the screen.

### Window.setShowInTaskbar(Boolean show)
_since v0.9.2_  
Control whether to show window in taskbar or dock. See also `show_in_taskbar` in [[Manifest-format]].

### Window.requestAttention(Boolean attention)

Pass `true` to indicate that the window needs user's action, pass `false` to cancel it. The final behaviour depends on the platform.

### Window.requestAttention(Integer count)
_since v0.10.2_  
Similar with the boolean version, on Windows platform you can specify number of times the frame flash(es)<br>
on OSX value < 0 will trigger `NSInformationalRequest` while value > 0 will trigger `NSCriticalRequest`<br>
on Linux the Integer value will be casted to Boolean

### Window.capturePage(callback [, image_format | config_object ]) 
_since v0.4.2_

Captures the visible area of the window. Note: a simple demo usage can be found here: https://gist.github.com/zhchbin/4749217 

`callback` should be a function that will be called when the the image data is ready. It looks like this:
```javascript
function(dataUrl) {...};
```
A `dataURL(string)` which encodes an image of the visible area of the captured
window. May be assigned to the 'src' property of an HTML Image element for display.

`image_format` is enumerated string ["jpeg", "png"]. Default is 'jpeg'.

_since v0.9.3_

It is now possible to define the `datatype` of the returned image by using an `config_object` as the second parameter.

This object should be like: 
```js
{ 
 format : "[jpeg|png]", 
 datatype : "[raw|buffer|datauri]" 
}
```
Where:  
`format` defaults to `jpeg`  
`datatype` defaults to `datauri`  

Example usage:
```js
// png as base64string
win.capturePage(function(base64string){
 // do something with the base64string
}, { format : 'png', datatype : 'raw'} );

// png as node buffer
win.capturePage(function(buffer){
 // do something with the buffer
}, { format : 'png', datatype : 'buffer'} );
```
### setProgressBar(progress)
_since v0.10.2_  
valid values are 0 to 1 <br>
val < 0 means remove the progress bar <br>
val > 1 means indeterminate <br>
on linux, only Ubuntu is supported, you'll need to specify the application `.desktop` file through `NW_DESKTOP` env. if `NW_DESKTOP` env variable is not found, it will assume `nw.desktop`

### setBadgeLabel(label)
_since v0.10.0-rc1_  
Windows and OSX only. Set the badge label on the window icon in taskbar or dock.<br>
_since v0.10.2_ the linux Ubuntu is supported, however the label is restricted to a string number only. You'll also need to specify the `.desktop` file for your application (see the note on `setProgressBar`)

### Window.cookies.*

_since v0.8.1_

This includes multiple functions to manipulate the cookies. The API is defined in the same way as [Chrome Extensions'](http://developer.chrome.com/extensions/cookies.html). node-webkit supports the `get`, `getAll`, `remove` and `set` methods; `onChanged` event (supporting both `addListener` and `removeListener` function on this event).

And anything related to `CookieStore` in the Chrome extension API is not supported, because there is only one global cookie store in node-webkit apps.

### Window.eval(frame, script)
_Since v0.9.0 and v0.8.5_  
Execute a piece of JavaScript in the window, if `frame` argument is null, or in the context of an iframe, if `frame` is an iframe object. The `script` argument is the content of the JavaScript source code.

### Window.evalNWBin(frame, path)
_Since v0.12.0-rc1_  
Load compiled JavaScript binary in the window, if `frame` argument is null; or in the context of an iframe, if `frame` is an iframe object. The `path` argument is the path of the JS binary compiled with `nwjc`, see https://github.com/nwjs/nw.js/wiki/Protect-JavaScript-source-code-with-v8-snapshot.

## Events

Following events can be listened by using `Window.on()` function, for more information on how to receive events, you can visit [EventEmitter](http://nodejs.org/api/events.html#events_class_events_eventemitter).

### close

The `close` event is a special event that will affect the result of the `Window.close()` function. If developer is listening to the `close` event of a window, the `Window.close()` call to that window will not close the window but send the `close` event.

Usually you would do some shutdown work in the callback of `close` event, and then call `this.close(true)` to really close the window, which will not be caught again. Forgetting to add `true` when calling `this.close()` in the callback will result in infinite loop.

And if the shutdown work takes some time, users may feel that the app is exiting slowly, which is bad experience, so you could just hide the window in the `close` event before really closing it to make a smooth user experience.

For use case you can see demo code of `Window.close()` above.

Since v0.8.4 on OSX, there is a parameter on the callback of this event. Its value will be set to 'quit' if the window is being closed by pressing 'Cmd-Q' (intent to quit application). Otherwise the value is undefined. See https://github.com/rogerwang/node-webkit/issues/430

### closed

The `closed` event is emitted **after** corresponding window is closed. Normally you'll not be able to get this event since after the window is closed all js objects will be released. But it's useful if you're listening this window's events in another window, whose objects will not be released.

```html
<script>
  var gui = require('nw.gui');

  // Open a new window.
  var win = gui.Window.open('popup.html');

  // Release the 'win' object here after the new window is closed.
  win.on('closed', function() {
    win = null;
  });

  // Listen to main window's close event
  gui.Window.get().on('close', function() {
    // Hide the window to give user the feeling of closing immediately
    this.hide();

    // If the new window is still open then close it.
    if (win != null)
      win.close(true);

    // After closing the new window, close the main window.
    this.close(true);
  });
</script>
```

### loading

_Requires node-webkit >= v0.3.5_

Emitted when the window starts to reload, normally you cannot catch this event because usually it's emitted before you actually setup the callback.

The only situation that you can catch this event is when you refresh the window and listen to this event in another window.

### loaded

_Requires node-webkit >= v0.3.5_

Emitted when the window is fully loaded, this event behaves the same with `window.onload`, but doesn't rely on the DOM.

### document-start
_since v0.9.0 and v0.8.5_ 

`function (frame) {}`  
Emitted when the document object in this window or a child iframe is available, after any files from css, but before any other DOM is constructed or any other script is run; 
* **frame** is the iframe object, or `null` if the event is for the window.  

See also: `inject-js-start` in [[Manifest-format]]

### document-end
_since v0.9.0 and v0.8.5_

`function (frame) {}`    
Emitted when the document object in this window or a child iframe is loaded, before the `onload` event is emitted. 
* **frame** is the iframe object, or `null` if the event is for the window.  

See also: `inject-js-end` in [[Manifest-format]]

### focus

Emitted when window gets focus.

### blur

Emitted when window loses focus.

### minimize

Emitted when window is minimized.

### restore

Emitted when window is restored from minimize state.

### maximize

Emitted when window is maximized.

### unmaximize

Emitted when window is restored from maximize state. Note that on some platforms window can be resized even when maximized, so the `unmaximize` may not be emitted when a maximized window is resized instead of being unmaximized

### move  
_since v0.8.2_  
Emitted after window is moved. The callback is called with 2 arguments: `(x, y)` for the new location of the upper-left corner of the window.

### resize  
_since v0.8.2_  
Emitted after window is resized. The callback is called with 2 arguments: `(width, height)` for the new size of the window.

### enter-fullscreen

Emitted when window enters fullscreen state.

### leave-fullscreen

Emitted when window leaves fullscreen state.

### zoom

Emitted when window zooming changed. It has a parameter indicating the new zoom level. See `Window.zoom` for the parameter's value definition.

### capturepagedone
Emitted after the capturePage method is called and image data is ready. See `Window.capturePage's` callback function for the parameter's value definition. 

### devtools-opened
Emitted after Devtools is opened by any means (since v0.8.0), or ready after calling `Window.showDevTools(id, headless)` with `headless` = `true`. The event callback has an `url` argument, which is the URL to load Devtools UI. See [[Devtools jail feature]] and [[Window]] for more information.

### devtools-closed

_since v0.8.0_

Emitted after Devtools is closed.

### new-win-policy

_since v0.9.0 and v0.8.5_

`function (frame, url, policy) {}`    
Emitted when a new window is requested from this window or a child iframe, e.g. user clicks a link with `_blank` target.
* **frame** is the object of the child iframe where the request is from, or `null` if it's from the top window.
* **url** is the address of the requested link
* **policy** is an object with the following methods:
 * `ignore()` : ignore the request, navigation won't happen.
 * `forceCurrent()` : force the link to be opened in the same frame
 * `forceDownload()` : force the link to be a downloadable, or open by external program
 * `forceNewWindow()` : force the link to be opened in a new window
 * `forceNewPopup()` : force the link to be opened in a new popup window
 * `setNewWindowManifest(m)` : control the options for the new popup window. The object `m` is in the same format as the `window` subfield in [[Manifest format]] (e.g. `{"frame" : false}`). _since v0.11.3_

## Issues

Now on linux, the function `setMaximumSize()/setMinimumSize()` and `setResizable()` can not be set at the same time. If do so, they all do not work. Please take this into consideration.

## See also

* [EventEmitter](http://nodejs.org/api/events.html#events_class_events_eventemitter)