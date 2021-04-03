
MobX 공식문서에서 action을 표기하는 방법 중, action.bound에 대한 설명을 보게 되었다. 설명만 들었을 때는 이게 왜 필요한 것인지가 감이 오지를 않았다.


- MobX에서 action.bound 예제 
```javascript
import { makeObservable, observable, action } from "mobx"

class Doubler {
    value = 0

    constructor(value) {
        makeObservable(this, {
            value: observable,
            increment: action.bound
        })
    }

    increment() {
        this.value++
        this.value++
    }
}

const doubler = new Doubler()

// Calling increment this way is safe as it is already bound.
setInterval(doubler.increment, 1000)
```

> Calling increment this way is safe as it is already bound.

setInterval 쪽에 쓰인 설명에 의하면, 저렇게 setInterval을 호출하여도 this가 안전하게 bound된다는 것이었다.

그래서 action.bound를 쓰는 경우와 그냥 action을 쓰는 경우에 대해 비교를 해보았다. 위의 코드에서 increment 메서드에 console.log(value)를 추가하고, this.value를 가져오는지 확인해보았다.

결론은 action.bound에서는 value가 잘 출력이 되는 반면, 그냥 action으로 표기한 경우에는 undefined를 출력하였다.

- action.bound의 경우

    <img width='50%' src='https://i.imgur.com/mN49eQd.png' />

- action의 경우

    <img width='50%' src='https://i.imgur.com/RupVMfC.png' />


예제를 MobX로 하기보다는 js로 확인해보았다.

```javascript
class Sky {
  constructor() {
    this.star = "shining";
  }
  say() {
    console.log(this.star);
  }
}
const sky = new Sky();
setInterval(sky.say, 1000);  // undefined
```
마찬가지로 undefined가 출력되었다. this가 sky에 바인드되는게 아니라, 다른 곳에 (아마 전역객체)에 바인드된 것 같았다. 

같은 역할을 하는 코드를 두고, Foo prototype안에 number를 두고, 전역 코드에도 number(여기서 포인트는 var로 선언하기!)를 두었다. 이 때, setInterval의 foo.say는 this.number를 'window'를 가져왔다. 이를 통해 foo.say의 this는 전역 객체에 바인드되는 것임을 알 수 있었다. 

![](https://i.imgur.com/OxPrWZU.png)

우선 MDN의 setInterval에서 설명하는 this에 대해 읽어보았다.(21년 2/20일에 수정된 핫한 글인 것 같다.)

> Code executed by setInterval() runs in a separate execution context than the function from which it was called. As a consequence, the this keyword for the called function is set to the window (or global) object, it is not the same as the this value for the function that called setTimeout.

> setInterval()에 의해 실행되는 코드는 호출된 함수가 실행된 실행 컨텍스트와는 다른 실행 컨텍스트에서 실행된다. 따라서 호출된 함수의 this가 전역객체(window나 global)에 바인드된다. 


이와 관련하여 내가 이해한바 + 여러 글들을 참고하여 setTimout, setInterval과 같은 WEB API에서
`setInterval(sky.say, 1000);`와 같이 콜백함수를 등록하였을 때, sky.say의 this가 전역객체인 이유를 설명해보겠다.

맨 처음에 자바스크립트 엔진이 전역 실행 컨텍스트를 만들어서 스택에 푸쉬하게 된다. 이후에 함수가 호출될때마다 함수 실행 컨텍스트를 만들어 스택에 푸쉬된다. stack top에 있는 실행 컨텍스트가 실행이 되고, 실행이 끝나면 pop이 된다. 

전역 실행 컨텍스트에서 하나씩 pc가 움직이면서 코드가 실행될 것이다. 이 때, setInterval은 비동기 함수이므로, 비동기 web api로 넘겨졌을 것이다. 지정된 시간이 흐른 후, setInterval의 콜백함수는 매크로태스크 큐에 들어가게 된다. 콜스택이 전부 비워졌을 시점에, 이벤트 루프는 마이크로 태스크 큐에 있는 태스크들을 전부 실행시키고, 이후 렌더링을 처리한다. 

그 다음 이벤트 루프는 매크로 태스크 큐에 있는 setInterval의 비동기 콜백함수를 하나 가져와서 실행시키게 된다.
이 때, setInterval의 콜백함수인 `sky.say`는 어떠한 객체의 메서드로서 호출된 것이 아니라 그냥 일반 함수가 호출된 것이다. 따라서 this가 sky 객체에 바인드되지 않는다. 일반 함수는 this가 전역객체에 바인드되기 때문이다. 이 때, 전역객체에 say라는 프로퍼티라 없으므로 undefined가 출력되는 것이다.

여기서 궁금한 점은 이벤트 루프가 콜스택에 있는 모든 EC가 사라진 후에 실행이 된다면, 어떻게 sky.say는 전역객체에서 원하는 프로퍼티를 찾는지에 대한 궁금증이었다. 


![](https://i.imgur.com/uHwWJEx.png)

sky.say 함수의 내부를 살펴보았을 때 \[[Scopes]]로 script와 global을 갖고 있었다.
내가 알기로는 함수의 \[[Scopes]] 프로퍼티는 함수가 생성될 때(EC의 변수객체에 함수가 등록될 때), 자신의 실행 환경과 자신을 포함하는 외부 함수의 변수 객체, 그리고 global을 가리키게 되는 것이다. 

sky.say의 \[[Scopes]]가 전역 객체를 참조하고 있으며, 이는 곧 sky.say의 스코프 체인으로 변수를 찾을 때, 전역객체에서도 변수를 찾을 수 있다는 것이다. 

궁금한건 정말 this가 전역 실행 컨텍스트가 pop된 후에도, 어떻게 전역객체를 가리킬 수 있는지이다...

----
## 번외 - setInterval의 콜백 함수의 this를 객체로 지정하기

그렇다면, sky.say가 제대로 this.star를 찾을 수 있게 하려면 어떻게 해야할까.
두 가지 방법이 있다. 

1. bind를 사용하여 this를 sky로 지정하기
```javascript
setInterval(sky.say.bind(sky), 1000);
```


2. 함수 스코프를 만든 후, sky 객체가 메서드를 호출하게 만들기
```javascript=
setInterval(() => sky.say(), 1000);
```

```javascript
setInterval(function () {
  sky.say();
}, 1000);

```



-----

## 번외 - const, let은 전역객체의 프로퍼티가 아니다.


const와 let을 사용하여 전역코드에서 변수를 선언하였어도, 그 변수는 전역객체의 프로퍼티가 아니라고 알고 있다. 반면 var로 선언한 변수는 전역 객체의 프로퍼티가 된다.

- var

    ![](https://i.imgur.com/OxPrWZU.png)


- const 

    ![](https://i.imgur.com/CjDKwRa.png)


- let

    ![](https://i.imgur.com/MTSe0QZ.png)


이와 관련하여 [스택오버플로우](https://stackoverflow.com/questions/28776079/do-let-statements-create-properties-on-the-global-object)에 설명이 있다.

----

## 더 읽어보면 좋은 글 & 참고한 글 to me...
- [ECMA-262-3 in detail. Chapter 3. This](http://dmitrysoshnikov.com/ecmascript/chapter-3-this/)
- [this, 실행 컨텍스트](https://velog.io/@04_miffy/2020-01-21-0201-%EC%9E%91%EC%84%B1%EB%90%A8)
- [Do let statements create properties on the global object? - stackoverflow](https://stackoverflow.com/questions/28776079/do-let-statements-create-properties-on-the-global-object)