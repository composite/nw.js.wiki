nw.js 기반 Window 객체와 일반 자바스크립트 컨텍스트는 차이점이 있습니다. 예를 들면, 각 윈도우는 각각의 전역 컨텍스트를 지니며 각각의 전역 생성자를 지니고 있습니다. (`Array` 나 `Object` 등.)

이게 웹 브라우저의 일반적인 관행이지만, 이렇게 하는게 더 좋습니다. 왜냐하면,

* 객체의 프로토타입이 특정 라이브러리([Prototype](http://prototypejs.org/))나 특정 스크립트에 변경되거나 확장되어도 다른 윈도우에 전혀 영향을 받지 않습니다.

* 개발자가 전역 스코프를 변조하는 실수([`new` 가 빠진 잘못된 생성자](http://ejohn.org/blog/simple-class-instantiation/) 참조)를 저질러도 다른 윈도우에 큰 영향이 가지 않습니다.

* 악성 앱이라 해도 다른 윈도우에 있는 보안적인 데이터 구조에 접근할 수 없습니다.

nw.js 에 구동하는 node 모듈들은 공유된 컨텍스트에서 돌아갑니다. (기본적으로 공유되었으나, 만약 분리된 컨텍스트 단위를 원한다면 `Window.open` 메소드 속성 인자에 `'new-instance': true` 필드 첨부하면 됩니다.)

## 스크립트의 컨텍스트 정의

`require()` (Node.js 의 [modules API](http://nodejs.org/docs/latest/api/modules.html)) 함수를 사용하여 스크립트를 첨부하면 Node 컨텍스트로 간주됩니다. (`require()`가 사용된 하위 모듈 모두 Node.js 컨텍스트를 엔진에서 처리한 후, 반환한 다음, 종료됩니다.)

만약 `<script src="...">` 태그나 jQuery의 [`$.getScript()`](http://api.jquery.com/jQuery.getScript/) 같은 동적 스크립트 기능을 사용할 경우, 해당 윈도우에만 범위를 가진 컨텍스트가 정의됩니다.

만약 모듈이 [매니페스트 파일](Manifest-format)에 정의된 [`"node-main"`](node-main) 필드에 스크립트를 첨부할 경우, 처음에는 Node 컨텍스트에서 실행되지만, 앱이 실행된 이후 `window` 컨텍스트에서 실행됩니다. (자세한 사항은 “[node-main](https://github.com/rogerwang/node-webkit/wiki/node-main)” 페이지를 참고하세요.)

## Node 컨텍스트의 기능 및 한계

Node 컨텍스트는 현재 스크립트 파일이 소속된 폴더경로를 가져오는 `__dirname` 변수를 사용할 수 있습니다.

node.js 의 `global` 객체는 Node 컨텍스트의 최상위 객체입니다. 모든 웹킷 기반 윈도우의 `window` 객체는 전역 객체가 아니며 Node 컨텍스트에서 암묵적으로 접근할 수 없습니다. (이는 [node-main](https://github.com/rogerwang/node-webkit/wiki/node-main) 페이지의 특이한 예외사항입니다.) 예를 들면, 모듈 내에 `window` 객체에 접근하려면 함수 인자 등으로 명시적으로 받아내어야 합니다.

또한 이는 `alert()`(엄밀히 `window.alert()` 메소드) 함수를 의지하면서 디버깅이 어려울 수 있습니다. 하지만 `console.log()` 같은 `console` 객체는 웹킷 엔진의 `console` 로 전달됩니다. 이는 “[개발자 도구](Debugging-with-devtools)” 페이지 “콘솔” 탭에 기재되어 있습니다.

You cannot use `require('nw.gui')` (to access the node-webkit's [GUI API](https://github.com/rogerwang/node-webkit/wiki/API-Overview-and-Notices)) from the Node's context, because there's no GUI outside of a window.
Node 컨텍스트 내에서는 `require('nw.gui')`(nw.js 의 [GUI API](API-Overview-and-Notices) 접근을 위한) 루틴을 실해할 수 없습니다. Node 컨텍스트 내에서는 GUI 윈도우가 없기 때문입니다.

브라우저에서 지원하는 기능 (`Worker` 나 `WebSocket` 인터페이스) 또한 Node 컨텍스트에서 지원하지 않습니다.

## 다른 스크립트의 상대 경로 취득하기

웹킷 컨텍스트에 정의된 상대경로는 해당 HTML 파일이 있는 폴더의 기준으로 잡습니다 (모든 브라우저에서도). node 모듈에 대한 상대 경로는 해당 모듈이 있는 폴더의 기준으로 잡는 다는 것(node.js 가 항상 그렇죠.)이 다르니 이것을 기억해 주십시오.

예를 들면 `/myApp/main.html` 파일을 아래와 같이 작성합니다.
```html
<html>
  <head>
    <!-- 이 스크립트는 현재 HTML 파일의 상대 경로로 찾을 겁니다. -->
    <script src="components/myComponent.js"></script>
  </head>
  <body>
    <script>
      // 이 파일은 이 스크립트가 포함된 HTML 파일의 상대 경로로 잡아낼 겁니다.
      var hello = require('./libs/myLib');
      // __dirname 변수는 웹킷 스크립트에 없습니다. node.js 모듈 내에서만 사용 가능합니다.
      console.log(__dirname); // undefined
    </script>
  </body>
</html>
```
`/myApp/components/myComponent.js` 파일에 다음과 같이 작성할 수 있습니다.
```javascript
// 이 파일은 웹킷 컨텍스트에 돌아가기 때문에 이 파일을 첨부한 HTML 파일을 기준으로 상대 경로를 잡습니다. 즉, 위 main.html 기준이 되는 거죠.

var something = require('./util.js'); // 이 파일은 /myApp/util.js 경로 기준으로 잡고 /myApp/components/util.js 경로에서 기준잡지 않습니다.

// __dirname 변수는 여전히 정의되지 않습니다.
console.log(__dirname); // undefined
```
그리고 `/myApp/libs/myLib.js` 파일은 이렇게 작성할 수 있습니다.
```javascript
// 이 파일은 Node 컨텍스트에서 구동됩니다. 이제 이 파일이 소속된 경로 기준으로 상대 경로를 잡게 됩니다.

var something = require('./otherUtil.js'); // 이 파일은 /myApp/libs/otherUtil.js 경로를 기준으로 잡습니다.

// __dirname 변수가 정의되었습니다.
console.log(__dirname); // '/myApp/libs'
```

## Working around differences of contexts

While differences of contexts are generally benefitial, sometimes they may constitute a problem in your (or some other person's) code, and a need for a workaround arises.

The most common cause for such problems is the behaviour of the `instanceof` operator in JavaScript. As you may [see in MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof), the operation `someValue instanceof someConstructor` tests whether an object has in its prototype chain the `prototype` property of the given constructor. However, if `someValue` is passed from a different JavaScript context, then it has its own line of ancestor objects, and the `someValue instanceof someConstructor` check fails inevitably.

For example, a simple check `someValue instanceof Array` cannot determine if a variable's value is an array's if it's passed from another context (see “[Determining with absolute accuracy whether or not a JavaScript object is an array](http://web.mit.edu/jwalden/www/isArray.html)” for details).

The same problem arises when the `.constructor` property is checked directly (for example, when `someValue.constructor === Array` is used instead of `someValue instanceof Array`).

The following constructors are children of the context-dependent global object, and thus their instances are affected:

* **Standard object types:** `Array`, `Boolean`, `Date`, `Function`, `Number`, `Object`, `RegExp`, `String`.

* **Typed array types:** `ArrayBuffer`, `DataView`, `Float32Array`, `Float64Array`, `Int16Array`, `Int32Array`, `Int8Array`, `Uint16Array`, `Uint32Array`, `Uint8Array`.

* **Error types:** `Error`, `EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `URIError`.

There are several ways to work around this problem.

### Avoiding instanceof

The easiest way to prevent context-related problems is to avoid using `instanceof` when a value may come from another JavaScript context. For example, you may use [`Array.isArray`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray) method to check whether a value is an array, and that method works reliably across contexts.

However, if such a convenient alternate method is not readily available, or when you face a problem in someone other's (not your own) code and patching that would need a hassle, then another workaround is necessary.

### Using a constructor from the other context

When you foresee passing a value to some other context, you may providently use a constructor from that context in order to construct your value. The value then would easily pass any `instanceof` checks in that context.

For example, the well-known [`async`](https://github.com/caolan/async) module used (in [its code](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js) dated 2013-05-20; it was fixed later) numerous `.constructor` checks (in lines [472](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js#L472), [505](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js#L505), [545](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js#L545), [675](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js#L675), [752](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js#L752)) and thus failed whenever it encountered an array from another context. For example, if you run the following code from a node-webkit's window context,

```js
require('async').waterfall([
   function(callback){
      console.log('1.');
      callback(null, 'one', 'two');
   },
   function(arg1, arg2, callback){
      console.log('2.');
      callback(null, 'three');
   },
   function(arg1, callback){
      console.log('3.');
      callback(null, 'done');
   }
], function (err, result) {
   console.log('Fin.');
   if( err ) throw err;
   console.log(result);
});
```
it throws the `Error: First argument to waterfall must be an array of functions` (erroneously thinking it's not an array).

Using the [`nwglobal`](https://github.com/Mithgol/nwglobal) module, you may access the Node's context's `Array` constructor and rewrite the above code:

```js
require('async').waterfall( require('nwglobal').Array(
   function(callback){
      console.log('1.');
      callback(null, 'one', 'two');
   },
   function(arg1, arg2, callback){
      console.log('2.');
      callback(null, 'three');
   },
   function(arg1, callback){
      console.log('3.');
      callback(null, 'done');
   }
), function (err, result) {
   console.log('Fin.');
   if( err ) throw err;
   console.log(result);
});
```

It makes the `async` module happy.

However, in some cases you cannot (or won't) use the constructor directly to create your value. (For example, as you may [see in MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function), using the `Function` constructor is less efficient than declaring a function, and it also does not create a closure.) In such cases another workaround is necessary.

### Replacing `__proto__`

The non-standard (but widely implemented) `__proto__` property of an object can be used (as you may [see in MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/proto)) to change the object's internal “&#91;&#91;Prototype&#93;&#93;” property (initially containing the prototype of its constructor).

When you foresee passing a value to some other context, you may providently replace the value's `__proto__` property with a constructor from that context. The value then would easily pass any `instanceof` checks in that context.

For example, the well-known [`async`](https://github.com/caolan/async) module used (in [its code](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js) dated 2013-05-20; it was fixed later) an `instanceof Function` check ([on line 428](https://github.com/caolan/async/blob/d8601a17ab0bc6a1572227998b6e9182637f37b6/lib/async.js#L428)) and thus it failed whenever it encountered a function from another context. For example, if you run the following code from a node-webkit's window context,

```js
var getData = function (callback) {
   setTimeout(function(){
       console.log('1.1: got data');
       callback();
   }, 300);
}
var makeFolder=  function (callback) {
   setTimeout(function(){
       console.log('1.1: made folder');
       callback();
   }, 200);
}
var writeFile= function(callback) {
   setTimeout(function(){
       console.log('1.1: wrote file');
       callback(null, 'myfile');
   }, 300);
}
var emailFiles= function(callback, results) {
   console.log('1.1: emailed file: '+results.writeFile);
   callback(null, results.writeFile);
}
require('async').auto({
   getData:getData ,
   makeFolder:makeFolder,
   writeFile: ['getData', 'makeFolder',writeFile],
   emailFiles: ['writeFile',emailFiles]
}, function(err, results) {
   console.log('1.1: err: '+ err);
   console.log('1.1: results: '+ results);
});
```

it throws the `has no method slice` error (erroneously thinking that the given value is not a function and thus it has to be an array, and then attempting to slice that “array”).

Using the [`nwglobal`](https://github.com/Mithgol/nwglobal) module, you may access the Node's context's `Function` constructor and rewrite the above code:

```js
var getData = function (callback) {
   setTimeout(function(){
       console.log('1.1: got data');
       callback();
   }, 300);
}
getData.__proto__ = require('nwglobal').Function;
var makeFolder=  function (callback) {
   setTimeout(function(){
       console.log('1.1: made folder');
       callback();
   }, 200);
}
makeFolder.__proto__ = require('nwglobal').Function;
var writeFile= function(callback) {
   setTimeout(function(){
       console.log('1.1: wrote file');
       callback(null, 'myfile');
   }, 300);
}
writeFile.__proto__ = require('nwglobal').Function;
var emailFiles= function(callback, results) {
   console.log('1.1: emailed file: '+results.writeFile);
   callback(null, results.writeFile);
}
emailFiles.__proto__ = require('nwglobal').Function;
require('async').auto({
   getData:getData ,
   makeFolder:makeFolder,
   writeFile: ['getData', 'makeFolder',writeFile],
   emailFiles: ['writeFile',emailFiles]
}, function(err, results) {
   console.log('1.1: err: '+ err);
   console.log('1.1: results: '+ results);
});
```

It makes the `async` module happy.

## Avoiding Node's setImmediate

Switching between WebKit's and Node's contexts takes some time.

In most cases this delay does not constitute a serious problem, but if you are in a WebKit's context and you are simply deferring some function's execution (in some *[hot spot](http://www.catb.org/jargon/html/H/hot-spot.html)* where the same function is likely to be deferred hundreds of times; for example, when you draw some 500 objects giving the WebKit its chance to redraw the window after each object's appearance rather than forcing the user to stare on a blank screen mindlessly), then using Node's [`setImmediate`](http://nodejs.org/docs/latest/api/timers.html#timers_setimmediate_callback_arg) (exported from some Node.js module) can actually become less “immediate” than you would be happy to experience.

To work around this problem it's usually enough to define (in WebKit's context) and use David Baron's [`setZeroTimeout`](http://dbaron.org/log/20100309-faster-timeouts) function instead of Node's `setImmediate`.

```js
// Only add setZeroTimeout to the window object, and hide
// everything else in a closure.
(function() {
   var timeouts = [];
   var messageName = "zero-timeout-message";

   // Like setTimeout, but only takes a function argument.
   // There's no time argument (always 0) and no function's arguments
   // (you have to use a closure if such arguments are necessary).
   function setZeroTimeout(fn) {
      timeouts.push(fn);
      window.postMessage(messageName, "*");
   }

   function handleMessage(event) {
      if (event.source == window && event.data == messageName) {
         event.stopPropagation();
         if (timeouts.length > 0) {
            var fn = timeouts.shift();
            fn();
         }
      }
   }

   window.addEventListener("message", handleMessage, true);

   // Add the one thing we want added to the window object.
   window.setZeroTimeout = setZeroTimeout;
})();
```

Using standard [`window.setTimeout(yourFunction, 0)`](https://developer.mozilla.org/en-US/docs/Web/API/Window.setTimeout) is less efficient because [HTML5 standard](http://www.whatwg.org/specs/web-apps/current-work/multipage/timers.html#timers) defines its minimal timeout as **4 milliseconds** even if `0` is given (i.e. even if you use `setTimeout` only 250 times, you already get a whole second of extra delay in your application).