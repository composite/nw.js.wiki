여기에서는 nw.js 개발을 시작하기 위한 약간의 튜토리얼이 첨가된 안내서입니다. 먼저 nw.js 바이너리를 준비하세요. (“[Downloads](https://github.com/nwjs/nw.js#downloads)” 섹션에서 다운받으세요. 또는 nw.js 를 직접 빌드하길 원한다면, [nw.js 빌드하기](Building-nw.js) 문서를 참조하세요.)

nw.js 는 [Chromium](http://www.chromium.org) 과 [io.js](http://iojs.org/) 기반으로 만들어졌습니다. node.js 모듈과 HTML5 DOM 모듈 간의 교환으로 웹 기술을 앱에 그대로 개발할 수 있는 환경을 제공합니다. 게다가 쉽게 웹 앱을 네이티브처럼 패키지를 만들 수 있습니다.

## 기본

nw.js 를 시작하기 위해 한번 간단한 프로그램을 만들어보도록 하겠습니다.

**Example 1. Hello World**

![Capture3](https://f.cloud.github.com/assets/2891424/279516/5fba0cca-912b-11e2-983d-c2e8a66c3706.PNG)

`index.html` 파일을 만드세요:

```html
<html>
<head>
<title>Hello World!</title>
</head>
<body>
<h1>Hello World!</h1>
</body>
</html>
```

`package.json` 파일을 만드세요:

```json
{
  "name": "nw-demo",
  "main": "index.html"
}
```

`index.html` 과 `package.json` 둘을 ZIP 압축하고 `app.nw` 로 이름을 바꾸세요:

    app.nw
    |-- package.json
    `-- index.html

빌드된 바이너리를 다운받고 `app.nw` 를 실행하세요:

```bash
$ ./nw app.nw
```

참고: 윈도우에서는 `app.nw` 를 `nw.exe` 파일로 드래그하여 실행이 가능합니다.



**Example 2. Native UI API**

![Capture4](https://f.cloud.github.com/assets/2891424/279875/e8572dd0-913d-11e2-8a82-ea021ca07ce6.PNG)

nw.js 에서는 네이티브 UI를 다루는 API를 제공합니다. 여기서 윈도우, 메뉴 등 여러가지를 제어할 수 있습니다.

이번 예제를 통해 메뉴를 생성해 보도록 하겠습니다.

```html
<html>
<head>
  <title> Menu </title>
</head>
<body>
<script>
// native UI library를 로드합니다.
var gui = require('nw.gui');

// 빈 메뉴를 생성합니다.
var menu = new gui.Menu();

// 몇가지 명명된 메뉴를 생성합니다.
menu.append(new gui.MenuItem({ label: 'Item A' }));
menu.append(new gui.MenuItem({ label: 'Item B' }));
menu.append(new gui.MenuItem({ type: 'separator' }));
menu.append(new gui.MenuItem({ label: 'Item C' }));

// 하나를 지워보죠.
menu.removeAt(1);

// 메뉴 아이템을 나열해 보겠습니다.
for (var i = 0; i < menu.items.length; ++i) {
  console.log(menu.items[i]);
}

// 메뉴명 하나를 추가하고 클릭 시 콜백을 구성합니다.
menu.append(new gui.MenuItem({
label: 'Click Me',
click: function() {
  // Create element in html body
  var element = document.createElement('div');
  element.appendChild(document.createTextNode('Clicked OK'));
  document.body.appendChild(element);
}
}));

// 컨텍스트 메뉴로 등록합니다.
document.body.addEventListener('contextmenu', function(ev) { 
  ev.preventDefault();
  // Popup at place you click
  menu.popup(ev.x, ev.y);
  return false;
}, false);

// 현재 윈도우를 불러옵니다.
var win = gui.Window.get();

// 윈도우 메뉴를 위한 메뉴바를 생성합니다.
var menubar = new gui.Menu({ type: 'menubar' });

// 빈 아이템을 만들죠.
var sub1 = new gui.Menu();


sub1.append(new gui.MenuItem({
label: 'Test1',
click: function() {
  var element = document.createElement('div');
  element.appendChild(document.createTextNode('Test 1'));
  document.body.appendChild(element);
}
}));

// 서브메뉴도 생성 가능합니다!
menubar.append(new gui.MenuItem({ label: 'Sub1', submenu: sub1}));

//윈도우 메뉴를 생성된 메뉴바로 할당합니다.
win.menu = menubar;

// 기존 메뉴 요소에 대한 콜백을 변경합니다.
menu.items[0].click = function() { 
    console.log("CLICK"); 
};

</script>  
</body>
</html>
```

**Example 3. Using node.js**

node.js 모듈을 DOM 스크립트에서 바로 불러올 수 있습니다. nw.js의 이 기능을 통해 무한한 가능성으로 앱을 제작할 수 있습니다.

```html
<html>
<body>
<script>
// node.js 모듈을 불러옵니다.
var os = require('os')
document.write('Our computer is: ', os.platform())
</script>
</body>
</html>
```


## 앱 실행 및 패키징

Now, we can write simple nw.js apps. Next is to learn how to run and package them. 

**Run the App**

There are two general ways to run apps for all platforms.

* From a folder. The startup path specifies this folder.
* From a .nw file (a renamed .zip-file). The startup path specifies the file.

For Example:

````bash
nw path_to_app_dir
nw path_to_app.nw
````

## Troubleshooting

Please read [[Troubleshooting]] if there are any problems.

Go back to [Wiki](https://github.com/nwjs/nw.js/wiki) for much more.