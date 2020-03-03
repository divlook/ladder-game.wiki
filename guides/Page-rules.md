## 페이지 규칙 (Page rules)

NextJs에서 페이지를 만들기 위해서는 `{workspace}/pages` 폴더에 [React Component](https://reactjs.org/docs/components-and-props.html)를 export 하는 `.js`, `.ts`, `.jsx`, `.tsx` 파일을 추가해야됩니다.

파일 이름을 기준으로 URL 경로가 생성되기때문에 [Kebab Case](https://zetawiki.com/wiki/%EC%BC%80%EB%B0%A5-%EC%BC%80%EC%9D%B4%EC%8A%A4_kebab-case)로 작성해주는게 좋습니다.

더 자세한 내용은 공식 가이드를 참고해주세요.

> https://nextjs.org/docs/basic-features/pages<br>
> https://nextjs.org/docs/routing/introduction

### Custom Document

`<html>`, `<body>` 태그를 수정하기 위해서는 `pages/_document.js` 파일을 생성해야합니다.

Font, Stylesheet, Script 등 HTML 문서에서 공통으로 사용되는 소스를 이 파일에 추가하세요.

- [pages/_document.tsx](https://github.com/divlook/ladder-game/blob/master/pages/_document.tsx)

> https://nextjs.org/docs/advanced-features/custom-document

### Custom App

앱의 초기화 작업이 필요한 경우 `pages/_app.js` 파일을 추가하여 커스터마이징 할 수 있습니다.

- [pages/_app.tsx](https://github.com/divlook/ladder-game/blob/master/pages/_app.tsx)

> https://nextjs.org/docs/advanced-features/custom-app
