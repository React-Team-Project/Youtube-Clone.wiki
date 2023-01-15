# Airbnb 리액트(jsx) 스타일 가이드
https://github.com/hwisaac/convention-airbnb/tree/master/react

## Table of contents
  1. [Basic Rules](#basic-rules)
  1. [Class vs `React.createClass` vs stateless](#class-vs-reactcreateclass-vs-stateless)
  1. [Mixins](#mixins)
  1. [Naming](#네이밍-naming)
  1. [Declaration](#선언--declaration-)
  1. [Alignment](#정렬-alignment)
  1. [Quotes](#따옴표--quotes-)
  1. [Spacing](#띄어쓰기-spacing)
  1. [Props](#props)
  1. [Refs](#refs)
  1. [Parentheses](#괄호-parentheses)
  1. [Tags](#닫기-태그-tags)
  1. [Methods](#메소드-methods)
  1. [Ordering](#작성-순서-ordering)
  1. [`isMounted`](#ismounted-사용금지)
## 기본 규칙

- 리액트 컴포넌트는 파일마다 **단 한개씩만**
  - 단, state가 없는 순수 컴포넌트인 경우에는 여러개도 괜찮다. (https://reactjs.org/docs/components-and-props.html) [[eslint]](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/no-multi-comp.md#ignorestateless)
- 항상 `JSX` 문법을 사용한다.
- **jsx가 아닌 파일로 앱을 초기화 하는 게 아니라면** `React.createElement` 를 절대 사용하지 않는다.
- `prop` 으로 **배열**이나 **객체**를 넘겨줄 때는, `arrayOf` , `objectOf`, or `shape` 를 사용하여 무엇을 담고 있는지 **명시해야** 한다.

**[⬆ back to top](#table-of-contents)**
## Class vs React.createClass vs stateless
- 인터널 state/ref 를 사용하는 경우 : `class extends React.Component` over `React.createClass` 사용 추천 [[eslint]](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/prefer-es6-class.md) [[eslint]](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/prefer-stateless-function.md)
```javascript
// bad createClass 로 클래스를 생성하는 거 대신 extends로 컴포넌트 클래스를 상속받아서 만든다
const Listing = React.createClass({
  // ...
  render() {
    return <div>{this.state.hello}</div>;
  }
});

// good
class Listing extends React.Component {
  // ...
  render() {
    return <div>{this.state.hello}</div>;
  }
}
```


- state 도 없고 ref 도 없는 경우: 일반 `functions` (화살표함수 말고) over classes:
  
```javascript
// bad
class Listing extends React.Component {
  render() {
    return <div>{this.props.hello}</div>;
  }
}

// bad 
const Listing = ({ hello }) => (
  <div>{hello}</div>
);

// good
function Listing({ hello }) {
  return <div>{hello}</div>;
}
```

**[⬆ back to top](#table-of-contents)**
## Mixins 
- mixins 사용 금지

> 왜냐면 믹스인은 종속성을 유도, 이름 충돌을 일으키고, 복잡성을 증가시킬 우려가 많기 때문이다 <br>
> 컴포넌트, 고차컴포넌트, 유틸리티 모듈로 대체해라.

**[⬆ back to top](#table-of-contents)**
## 네이밍 (Naming)
- **Extensions** : 리액트 컴포넌트를 만들때는 `.jsx` 파일로 작성한다
- **Filename** : 파일명은 파스칼 케이스로 작성한다 (예시: `ReservationCard.jsx`)
- **Reference Naming** : 리액트 컴포넌트면 PascalCase, 그 인스턴스는 camelCase [[eslint]](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-pascal-case.md)

```javascript
// bad
import reservationCard from './ReservationCard';

// good
import ReservationCard from './ReservationCard';

// bad
const ReservationItem = <ReservationCard />;

// good 
const reservationItem = <ReservationCard />;
```

- **Component Naming** : 컴포넌트 이름을 파일명으로 사용한다. (단, 디렉토리의 루트 컴포넌트인 경우 `index.jsx` 를 파일명으로 하고, 컴포넌트명은 디렉토리 이름을 사용한다. )
```javascript
// bad: Footer 폴더의 루트 컴포넌트는 index.jsx 파일이다.
import Footer from './Footer/Footer';

// bad: 루트 컴포넌트인 index 파일은 직접 import 하지 않는다.
import Footer from './Footer/index';

// good 
import Footer from './Footer';
```

- **Higher-order Component Naming** : 고차 컴포넌트들의 이름을 합성해서 사용한다. passed-in 컴포넌트의 이름은 generated 컴포넌트의  `displayName`로 한다. 예를 들어, 고차 컴포넌트 `withFoo()`, passed 컴포넌트 `Bar` 는 `withFoo(Bar)` 라는 displayName 을 사용하는 컴포넌트를 생성한다.

> 이유: 컴포넌트의 `displayName` 은 개발자툴이나 에러메세지에 사용될 수 있고, 이름으로 그 관계성을 나타내줘야 무슨 일이 일어났는지 이해할 수 있다.

```javascript
// bad
export default function withFoo(WrappedComponent) {
  return function WithFoo(props) {
    return <WrappedComponent {...props} foo />;
  }
}

// good
export default function withFoo(WrappedComponent) {
  function WithFoo(props) {
    return <WrappedComponent {...props} foo />;
  }

  const wrappedComponentName = WrappedComponent.displayName
    || WrappedComponent.name
    || 'Component';

  WithFoo.displayName = `withFoo(${wrappedComponentName})`;
  return WithFoo;
}
```

- **Props Naming** : DOM 컴포넌트에 쓰이는 프롭명을 사용하지 말자. (해당 이름들은 원래 목적대로 써야 한다)
> 이유: 코드의 가독성과 유지보수, 버그 발생 때문
```javascript
// bad
<MyComponent style="fancy" />

// bad
<MyComponent className="fancy" />

// good
<MyComponent variant="fancy" />
```
**[⬆ back to top](#table-of-contents)**
## 선언 ( Declaration )
- 컴포넌트의 이름을 지을 때 `displayName`를 쓰지 말자. 대신에 reference 로 이름 짓자
```javascript
// bad
export default React.createClass({
  displayName: 'ReservationCard', // 사용 금지
  // stuff goes here
});

// good
export default class ReservationCard extends React.Component {
}
```
**[⬆ back to top](#table-of-contents)**
## 정렬 (Alignment)
- JSX 문법에 대한 다음 정렬 스타일을 사용한다 [react/jsx-closing-bracket-location](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md)  [react/jsx-closing-tag-location](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-closing-tag-location.md)

```javascript
// bad
<Foo superLongParam="bar"
     anotherSuperLongParam="baz" />

// good
<Foo
  superLongParam="bar"
  anotherSuperLongParam="baz"
/>

// props 를 한 줄안에 쓸 수 있으면 줄 바꿈 처리하지 않는다
<Foo bar="bar" />

// children 은 들여쓰기를 해준다.
<Foo
  superLongParam="bar"
  anotherSuperLongParam="baz"
>
  <Quux />
</Foo>

// bad
{showButton &&
  <Button />
}

// bad
{
  showButton &&
    <Button />
}

// good
{showButton && (
  <Button />
)}

// good
{showButton && <Button />}

// good
{someReallyLongConditional
  && anotherLongConditional
  && (
    <Foo
      superLongParam="bar"
      anotherSuperLongParam="baz"
    />
  )
}

// good
{someConditional ? (
  <Foo />
) : (
  <Foo
    superLongParam="bar"
    anotherSuperLongParam="baz"
  />
)}
```
**[⬆ back to top](#table-of-contents)**
## 따옴표 ( Quotes )
- JSX 문법에서는 항상 double quote(`"`)를 사용한다. 단, 다른 모든 JS 에서는 single quote(`'`)를 사용한다. [[jsx-quotes]](https://eslint.org/docs/latest/rules/jsx-quotes)
> 이유: HTML 속성에서 큰따옴표(`"`)를 사용하기 때문에, JSX 에서 이 컨벤션을 따르기 위해서임

```jsx
// bad : jsx 문법 double quote 를 사용해야 함
<Foo bar='bar' />

// good
<Foo bar="bar" />

// bad :  {} 안에서는 js 문법 single quote 사용해야 함
<Foo style={{ left: "20px" }} />

// good
<Foo style={{ left: '20px' }} />
```
**[⬆ back to top](#table-of-contents)**
## 띄어쓰기 (Spacing)

  -  `self-closing tag` 로 `/>` 를 사용할 때 앞에 한칸 띄운다. eslint : [`no-multi-spaces`](https://eslint.org/docs/rules/no-multi-spaces), [`react/jsx-tag-spacing`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-tag-spacing.md)

```jsx
// bad
<Foo/>

// very bad
<Foo                 />

// bad
<Foo
  />

// good
<Foo />
```

  - 중괄호 {} 에는 빈공간 패딩을 주지 않는다. eslint: [`react/jsx-curly-spacing`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-curly-spacing.md)

```jsx
// bad
<Foo bar={ baz } />

// good
<Foo bar={baz} />
```
**[⬆ back to top](#table-of-contents)**
## Props

  - 프롭의 이름은 camelCase 를 사용한다., 만약 프롭으로 넘겨주는 값이 리액트 컴포넌트일 경우 PascalCase 를 사용한다

    ```jsx
    // bad
    <Foo
      UserName="hello"
      phone_number={12345678}
    />

    // good
    <Foo
      userName="hello"
      phoneNumber={12345678}
      Component={SomeComponent}
    />
    ```

  - 프롭에 넘겨주는 값이 명시적으로 `true`인 경우 `value`를 생략한다. eslint: [`react/jsx-boolean-value`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-boolean-value.md)

    ```jsx
    // bad: hidden 은 boolean 을 value로 가지며, {true}를 넘겨줄 때 ={true }생략한다
    <Foo
      hidden={true}
    />

    // good
    <Foo
      hidden
    />

    // good
    <Foo hidden />
    ```

  - `<img>` 태그에는 항상 `alt` 프롭을 포함 시킨다. 만약에 이미지가 presentational인 경우라면, `alt` 에 빈 문자열을 사용하거나 `<img>`  `role="presentation"`를 포함해야 한다. eslint: [`jsx-a11y/alt-text`](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/alt-text.md)

    ```jsx
    // bad
    <img src="hello.jpg" />

    // good
    <img src="hello.jpg" alt="Me waving hello" />

    // good
    <img src="hello.jpg" alt="" />

    // good
    <img src="hello.jpg" role="presentation" />
    ```

  - `<img>`의 `alt` props 로 절대로 "image", "photo", 혹은 "picture"의 단어를 사용하지 않는다. eslint: [`jsx-a11y/img-redundant-alt`](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/img-redundant-alt.md)

    > 이유 : 스크린헤더는 원래 `img` 요소를 '이미지'라고 명시 하기 때문에 이러한 정보는 alt text로 포함 시킬 필요가 없기 때문

    ```jsx
    // bad : 'picture' 라는 정보를 알려줄 필요가 없다
    <img src="hello.jpg" alt="Picture of me waving hello" />

    // good
    <img src="hello.jpg" alt="Me waving hello" />
    ```

  - `role` 에는 유효하면서, 추상적이지 않은 [ARIA roles](https://www.w3.org/TR/wai-aria/#usage_intro)을 사용하라. eslint: [`jsx-a11y/aria-role`](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/aria-role.md)

    ```jsx
    // bad - ARIA role이 아님
    <div role="datepicker" />

    // bad - 추상적인 ARIA role
    <div role="range" />

    // good
    <div role="button" />
    ```

  - `accessKey` 를 요소에 사용하지 않는다. eslint: [`jsx-a11y/no-access-key`](https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/no-access-key.md)

  > 이유: 키보드 단축키와 키보드 커맨드간의 충돌이 일어나거나 '접근성'에 대한 복잡도가 올라갈 수 있다. 

  ```jsx
  // bad
  <div accessKey="h" />

  // good
  <div />
  ```

  - 배열의 인덱스를 `key` 프롭에 전달하지 않는다. 보다 안정적인 ID 값을 전달해야 한다.  [`react/no-array-index-key`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-array-index-key.md)

> 이유: stable ID 를 사용하지 않는 건 [an anti-pattern](https://medium.com/@robinpokorny/index-as-a-key-is-an-anti-pattern-e0349aece318)이기 때문이다. 왜냐면 이것은 퍼포먼스에 부정적인 영향을 끼치고 컴포넌트의 state에 많은 이슈들 야기한다. 

아이템의 순서가 바뀔 가능성이 있으면 더더욱 우리는 key 값으로 index를 사용하는걸 추천하지 않는다. 

  ```jsx
  // bad : key 에 todos 의 인덱스 값을 넣음
  {todos.map((todo, index) =>
    <Todo
      {...todo}
      key={index}
    />
  )}

  // good
  {todos.map(todo => (
    <Todo
      {...todo}
      key={todo.id}
    />
  ))}
  ```

  - 모든 옵셔널 props 에 대해서도 항상 명시적인 defaultProps 를 정의해야 한다.

  > 이유: `propTypes`는 일종의 문서 양식이다. `defaultProps`를 정의하는 것은 너의 코드를 읽는 사람들로 하여금 '추측'하지 않도록 도와주고, 거기다 너는 타입체크하는 코드를 생략할 수 있게 해준다. (그냥 typescript 권장)

  ```jsx
  // bad
  function SFC({ foo, bar, children }) {
    return <div>{foo}{bar}{children}</div>;
  }
  SFC.propTypes = {
    foo: PropTypes.number.isRequired,
    bar: PropTypes.string,
    children: PropTypes.node,
  };

  // good
  function SFC({ foo, bar, children }) {
    return <div>{foo}{bar}{children}</div>;
  }
  SFC.propTypes = {
    foo: PropTypes.number.isRequired,
    bar: PropTypes.string,
    children: PropTypes.node,
  };
  SFC.defaultProps = {
    bar: '',
    children: null,
  };
  ```

  - props 를 spread 하는 걸 매우 조심해야 한다
  > 이유 : 만약 그렇지 않으면 니가 원치 않는 프롭들 까지 컴포넌트에 전달하게 된다. 그리고 리액트 v15.6.1 이전 버전을 쓴다면 너는 [유효하지 않은 HTML 속성을 DOM에 전달](https://reactjs.org/blog/2017/09/08/dom-attributes-in-react-16.html)할 수 있다.

  예외:

  - HOCs that proxy down props and hoist propTypes

  ```jsx
  function HOC(WrappedComponent) {
    return class Proxy extends React.Component {
      Proxy.propTypes = {
        text: PropTypes.string,
        isLoading: PropTypes.bool
      };

      render() {
        return <WrappedComponent {...this.props} />
      }
    }
  }
  ```

  - 명시적인 프롭들로 잘 알려진 객체일 경우 이를 spread 하는 것이 때때론 매우 유용하다 ex- 리액트 컴포넌트를 Mocha's beforeEach construct 로 테스팅 하는 경우 

  ```jsx
  export default function Foo {
    const props = {
      text: '',
      isPublished: false
    }

    return (<div {...props} />);
  }
  ```

  >사용 설명서:
  >가능한한 불필요한 props 를 최대한 필터링 해라. 또한, [prop-types-exact](https://www.npmjs.com/package/prop-types-exact)를 적용하여 버그 발생을 방지하는 것에 집중해라

  ```jsx
  // bad
  render() {
    const { irrelevantProp, ...relevantProps } = this.props;
    return <WrappedComponent {...this.props} />
  }

  // good
  render() {
    const { irrelevantProp, ...relevantProps } = this.props;
    return <WrappedComponent {...relevantProps} />
  }
  ```
**[⬆ back to top](#table-of-contents)**
## Refs

  - ref속성에는 항상 ref 콜백을 사용한다.. eslint: [`react/no-string-refs`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-string-refs.md)

    ```jsx
    // bad
    <Foo
      ref="myRef"
    />

    // good
    <Foo
      ref={(ref) => { this.myRef = ref; }}
    />
    ```
**[⬆ back to top](#table-of-contents)**

## 괄호 (Parentheses)

-  JSX 태그가 1줄을 넘으면 괄호를 감싸서 리턴한다. eslint: [`react/jsx-wrap-multilines`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-wrap-multilines.md)

    ```jsx
    // bad : MyComponent 를 괄호로 감싸지 않았음
    render() {
      return <MyComponent variant="long body" foo="bar">
               <MyChild />
             </MyComponent>;
    }

    // good
    render() {
      return (
        <MyComponent variant="long body" foo="bar">
          <MyChild />
        </MyComponent>
      );
    }

    // good, 한 줄밖에 안되므로 괄호 안써도 됨
    render() {
      const body = <div>hello</div>;
      return <MyComponent>{body}</MyComponent>;
    }
    ```
**[⬆ back to top](#table-of-contents)**
## 닫기 태그 (Tags)

  - children 이 없으면 self-closing 태그를 사용한다. eslint: [`react/self-closing-comp`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/self-closing-comp.md)

    ```jsx
    // bad
    <Foo variant="stuff"></Foo>

    // good
    <Foo variant="stuff" />
    ```

  - 컴포넌트의 props 가 여러줄인 경우 self-closing 태그는 새로운 줄에다 작성한다. eslint: [`react/jsx-closing-bracket-location`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md)

    ```jsx
    // bad
    <Foo
      bar="bar"
      baz="baz" />

    // good
    <Foo
      bar="bar"
      baz="baz"
    />
    ```
**[⬆ back to top](#table-of-contents)**

## 메소드 (Methods)

  - 로컬변수에 접근할 때 화살표 함수를 사용하라. 이것은 이벤트 핸들러에 데이터를 추가로 전달할 필요가 있을 때 편리하게 해줄 것이다. , [성능에 악영향을 주지](https://www.bignerdranch.com/blog/choosing-the-best-approach-for-react-event-handlers/) 않도록 조심해라, 특히 PureComponents일 수 있는 커스텀 컴포넌트가 전달될 경우 매번 불필요한 렌더링을 트리거하기 때문이다. 

    ```jsx
    function ItemList(props) {
      return (
        <ul>
          {props.items.map((item, index) => (
            <Item
              key={item.key}
              onClick={(event) => { doSomethingWith(event, item.name, index); }}
            />
          ))}
        </ul>
      );
    }
    ```

  - 생성자에서 랜더 method 와 이벤트 핸들러를 바인딩해라.  eslint: [`react/jsx-no-bind`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-bind.md)

    > 이유: 랜더 경로에 있는 바인드 콜은 매 단일 랜더마다 새로운 함수를 생성한다. 클래스 fields 에서는화살표 함수를 사용하지 않는다. 왜냐면 [테스트를 하거나 디버깅을 어렵게 만들고 퍼포먼스에 부정적인 영향](https://medium.com/@charpeni/arrow-functions-in-class-properties-might-not-be-as-great-as-we-think-3b3551c440b1)을 끼칠 수 있기 때문이다. 게다가 컨셉상으로도 클래스 fileds 는 data 를 위한 영역이지 logic 을 위한 영역이 아니다.

    ```jsx
    // bad
    class extends React.Component {
      onClickDiv() {
        // do stuff
      }

      render() {
        return <div onClick={this.onClickDiv.bind(this)} />;
      }
    }

    // very bad
    class extends React.Component {
      onClickDiv = () => {
        // do stuff
      }

      render() {
        return <div onClick={this.onClickDiv} />
      }
    }

    // good
    class extends React.Component {
      constructor(props) {
        super(props);

        this.onClickDiv = this.onClickDiv.bind(this);
      }

      onClickDiv() {
        // do stuff
      }

      render() {
        return <div onClick={this.onClickDiv} />;
      }
    }
    ```

  - 리액트 컴포넌트의 내부 메소드에는 언더스코어(`_`)를 접두사로 쓰지 않는다.
    > 이유 : 언더스코어 접두사는 다른 프로그래밍 언어에서 privacy 를 위한 컨벤션으로 사용하곤 한다. 그에 비해 JavaScript 에서는 privacy 를 나타내기 위한 공식적인 지원이 없다. (전부 public이다.) 너의 의도와 상관없이, 언더스코어 접두사를 properties 에 붙인다고 해서 private 가 되지 않는다. 
    >>참고: <br>[["왜 리액트 컴포넌트의 내부 메소드에 underscore prefixes가 나쁜가" issues#1024]](https://github.com/airbnb/javascript/issues/1024)<br>[["privae에 대한 underscore prefixes"isseus#490]](https://github.com/airbnb/javascript/issues/490)

    ```jsx
    // bad
    React.createClass({
      _onClickSubmit() {
        // do stuff
      },

      // other stuff
    });

    // good
    class extends React.Component {
      onClickSubmit() {
        // do stuff
      }

      // other stuff
    }
    ```

  - 랜더 메소드는 리턴값이 있어야 한다. eslint: [`react/require-render-return`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/require-render-return.md)

    ```jsx
    // bad
    render() {
      (<div />);
    }

    // good
    render() {
      return (<div />);
    }
    ```
**[⬆ back to top](#table-of-contents)**
## 작성 순서 (Ordering)

  - `class extends React.Component` 의 작성 순서

  1. optional `static` methods
  2. `constructor`
  3. `getChildContext`
  4. `componentWillMount`
  5. `componentDidMount`
  6. `componentWillReceiveProps`
  7. `shouldComponentUpdate`
  8. `componentWillUpdate`
  9. `componentDidUpdate`
  10. `componentWillUnmount`
  11. *"handle" 단어로 시작하는 이벤트 핸들러* ( 예시 : `handleSubmit()` or `handleChangeDescription()`)
  12. *'on' 단어로 시작하는 이벤트 핸들러* like `onClickSubmit()` or `onChangeDescription()`
  13. *`render`에 관한 getter 메소드* like `getSelectReason()` or `getFooterContent()`
  14. *옵셔널 render 메소드* like `renderNavigation()` or `renderProfilePicture()`
  15. `render`

  - 정의하는 방법:  `propTypes`, `defaultProps`, `contextTypes`, etc...

    ```jsx
    import React from 'react';
    import PropTypes from 'prop-types';

    const propTypes = {
      id: PropTypes.number.isRequired,
      url: PropTypes.string.isRequired,
      text: PropTypes.string,
    };

    const defaultProps = {
      text: 'Hello World',
    };

    class Link extends React.Component {
      static methodsAreOk() {
        return true;
      }

      render() {
        return <a href={this.props.url} data-id={this.props.id}>{this.props.text}</a>;
      }
    }

    Link.propTypes = propTypes;
    Link.defaultProps = defaultProps;

    export default Link;
    ```

  - `React.createClass` 의 작성 순서: eslint: [`react/sort-comp`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/sort-comp.md)

  1. `displayName`
  2. `propTypes`
  3. `contextTypes`
  4. `childContextTypes`
  5. `mixins`
  6. `statics`
  7. `defaultProps`
  8. `getDefaultProps`
  9. `getInitialState`
  10. `getChildContext`
  11. `componentWillMount`
  12. `componentDidMount`
  13. `componentWillReceiveProps`
  14. `shouldComponentUpdate`
  15. `componentWillUpdate`
  16. `componentDidUpdate`
  17. `componentWillUnmount`
  18. *클릭 핸들러 or 이벤트 핸들러* ( 예시 : `onClickSubmit()` or `onChangeDescription()` )
  19. *getter 메소드 for `render`* (예시 : `getSelectReason()` or `getFooterContent()` )
  20. *optional render 메소드* (예시 : `renderNavigation()` or `renderProfilePicture()` )
  21. `render`

**[⬆ back to top](#table-of-contents)**

## `isMounted` 사용금지

  - `isMounted` 사용금지. eslint: [`react/no-is-mounted`](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-is-mounted.md)

  > 이유 : [`isMounted`는 anti-pattern 이다][anti-pattern]. `isMounted` 는 ES6에서 클래스를 사용시 때 사용할 수 없고 공식적으로 폐기될 예정기 때문.

  [anti-pattern]: https://facebook.github.io/react/blog/2015/12/16/ismounted-antipattern.html


**[⬆ back to top](#table-of-contents)**
