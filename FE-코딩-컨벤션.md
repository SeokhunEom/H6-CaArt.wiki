### Naming Rule

```markdown
- 변수, 함수 : `camelCase`
- 컴포넌트 파일 : `PascalCase`
- className : `camelCase`
- interface, type : `PascalCase`
- 상수 : `UPPERCASE_SNAKE_CASE` (ex:MAX_CONTENT_INDEX)
- 리소스(폴더, 파일) : `camelCase`
- json 파일 : `lowcase_snake_case`
- 이미지 이름은 `형태_의미_상태` 순서
```

### ESLint Setting

> **airbnb style guide**
>

[](https://github.com/apple77y/javascript/tree/master/react)

### Prettier Setting

```markdown
module.exports = {
  printWidth: 80, // 한 줄 최대 문자 수
  tabWidth: 2, // 들여쓰기 시, 탭 너비
  useTabs: false, // 스페이스 대신 탭 사용
  semi: true, // 문장 끝 세미콜론 사용
  singleQuote: true, // 작은 따옴표 사용
  trailingComma: 'all', // 꼬리 콤마 사용
  bracketSpacing: true, // 중괄호 내에 공백 사용
  arrowParens: 'avoid', // 화살표 함수 단일 인자 시, 괄호 생략
  proseWrap: 'never', // 마크다운 포매팅 제외
  endOfLine: 'auto', // 개행문자 유지 (혼합일 경우, 첫 줄 개행문자로 통일)
};
```

### Project Directory Structure

```markdown
/src
├── /components
│   ├── /Button
│   │   └── Button.js
│   ├── /Footer
│   │   └── Footer.js
│   └── /Header
│       └── Header.js
├── index.js
├── /pages
│   ├── /HomePage
│   │   └── HomePage.js
│   └── /ProfilePage
│       └── ProfilePage.js
└── /services
    └── api.js
```