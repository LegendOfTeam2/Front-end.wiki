# Code Convention
### 폴더 구조
![image](https://user-images.githubusercontent.com/44804024/193393462-1aa58507-69a0-457e-b6a0-531344a8879f.png)

- assets/images: 사이트 내에서 사용되는 정적 이미지 파일을 모아놓은 폴더
- assets/styled: 사이트 내에서 사용되는 정적 스타일 파일을 모아놓은 폴더
- components: 각 기능별 컴포넌트들을 모아놓은 폴더
- elements : 자주 사용되는 작은 단위의 element를 재사용하기 쉽게 component화 시킨 파일들이 있는 폴더
- pages: 리액트 앱 내에서 사용되는 페이지들을 모아놓은 폴더
- shared : 페이지내에서 공통적으로 사용되는 router, themeProvider, toast를 모아놓은 폴더
- utils : 페이지내에서 재사용되는 기능들을 함수화 시켜 놓은 파일들이 있는 폴더
- utils/apis : REST API 명세서에 따라 기능별로 axios 호출 코드를 모아놓은 파일들이 존재하는 폴더
- utils/apis/api: basic / auth / form-data 별로 생성한 axios 파일들이 모여있는 폴더
- zustand: 전역 상태 관리 및 비동기 통신을 기능 별로 분리해놓은 파일들이 존재하는 폴더

### import 순서
- import 순서 : react > zustand > packages > utils > pages > components > elements > assets
- components 내부 로직파트 코드 작성 순서 : zustand > react(useState, useRef...) > 패키지 및 데이터 처리 관련 코드 > useEffect

### CSS 작성 규칙
- GlobalStyle 적용
- ThemeProvider에 작성된 fontSizes, fontWeights, lineHeights 활용

### Prettier
- Tab Size: 2
- Semi: enable
- Single Quote: enable
- JSX Single Quote: enable
- Print Width: 80

# Git Flow
![Blank document (1) (1)](https://user-images.githubusercontent.com/44804024/193394737-71e7206a-5710-4651-835e-261db847da8c.png)
### git commit
```
(Feat) => 새로운 기능 추가
(Create) => 새로운 컴포넌트 생성
(Design) => CSS 등 사용자 UI 디자인 변경
(FIX) => 기능 수정
(Refactor) => 프로덕션 코드 리팩토링
(Comment) => 주석 추가 / 변경 / 삭제
(Rename) => 파일 혹은 폴더명 수정 및 이동
(Remove) => 파일 삭제
(Docs) => 문서 수정
(Chore) => 그 외 작은것들

[작성 예시]
> git commit -m "FEAT) refresh token 갱신 기능 추가

api.js 파일 interceptor.response 추가하여 token 갱신 가능

#(issue number) 또는 이슈 없음"
```