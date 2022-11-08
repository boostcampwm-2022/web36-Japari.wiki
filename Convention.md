## 네이밍 컨벤션
### CSS
- `kebab-case`
### DB
- `snake_case`
### 파일, 폴더 이름
- 클래스, 컴포넌트 파일 
  - `PascalCase`
- 그 외 파일, 폴더 
  - `camelCase`
### JS
- 변수, 함수 
  - `camelCase`
- 클래스, 컴포넌트 
  - `PascalCase`
### 기타
- 그 외 규칙은 코드 리뷰를 하면서 맞춰가기로 결정

## 코드 스타일
### Prettier
```js
{
  "singleQuote": false,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 120,
  "arrowParens": "avoid"
}
```

### Eslint <br />
  `npx eslint --init` 으로 최초 설정 후 prettier, react, react-hooks 관련 설정 추가
```js
  module.exports = {
  env: {
    browser: true,
    es2021: true,
  },
  plugins: ["react", "react-hooks", "@typescript-eslint"],
  extends: [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:prettier/recommended",
  ],
  parser: "@typescript-eslint/parser",
  parserOptions: {
    ecmaVersion: "latest",
    sourceType: "module",
    project: "./tsconfig.json",
  },
  rules: {},
  settings: {
    react: {
      version: "detect",
    },
  },
};
```