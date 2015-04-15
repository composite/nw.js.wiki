어떻게 구동이 되지 않습니까?

## 소리
오디오는 당연히 돌아갈 겁니다. 아무래도 mp3 코덱이나 다른 무료가 아닌 미디어 포멧 문제가 되겠죠. 자세한 사항은 [video 와 audio 태그에 mp3 및 H264 형식 지원](Support-mp3-and-H264 in-video-and-audio-tag)을 참고하세요.

## WebGL
윈도우의 경우 DirectX 기반의 DLL 파일 2개가 필요합니다. 그래도 안 된다면 당신 컴퓨터에 설치된 그래픽 카드가 크로미움 엔진 블랙 리스트에 등재될 수도 있습니다. (역자주: NVidia Optimus가 대표적 블랙리스트) 자세한 사항은 다음 링크를 참조하세요.
https://github.com/rogerwang/node-webkit/issues/185

몇몇 CSS 속성이 정확히 동작하지 않을 때도 있습니다. 예를 들면 `-webkit-transform:translateZ(-1000px);`. 이 또한 WebGL 문제입니다.

## 실행중인 자바스크립트가 CSS 애니메이션을 막는 현상

이 경우 보통 같은 스레드에서 돌아갈 때 나타나는 증상입니다.

이 경우 크로미움 실행 인자에 `--enable-threaded-compositing` 인자를 [매니페스트 형식](Manifest-format)의 [`chromium-args`] 속성에 넣어 해결할 수 있습니다.

## libudev.so.0 누락

nw.js 가 아래와 같은 오류로 돌아가지 않을 수 있습니다.

````
nw: error while loading shared libraries: libudev.so.0: cannot open shared object file: No such file or directory
````

관련 이슈는 [#136](https://github.com/rogerwang/node-webkit/issues/136), [#770](https://github.com/rogerwang/node-webkit/issues/770) 등을 참조하시고, [libudev.so.0 누락 문제 해결](The-solution-of-lacking-libudev.so.0) 페이지에서 임시적으로 해결할 수 있는 방법을 제공합니다.