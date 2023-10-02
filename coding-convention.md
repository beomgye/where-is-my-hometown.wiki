**Loading,Error 등 공용컴포넌트들 네이밍은 index.jsx로 통일**

**export 절대경로 설정**

**styled-component 컴포넌트가 3개 이상이 되면 파일로 따로 나눈다.**

**서버요청 관련 코드에서는 try catch문으로 묶어준다**

**화살표 함수를 기본으로 한다.**

```js
const arrow = ( ) = > {

}

export default arrow
```

- Hook, utils 형식

```js
export const TEXT_CODE = () => {
  const test = useState("");
};
```
