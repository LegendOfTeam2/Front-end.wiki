# Code Convention
### 폴더 구조
![image](https://user-images.githubusercontent.com/44804024/193393462-1aa58507-69a0-457e-b6a0-531344a8879f.png)

- assets/images: 사이트 내에서 사용되는 정적 이미지 파일을 모아놓은 폴더입니다.
- assets/styled: 사이트 내에서 사용되는 정적 스타일 파일을 모아놓은 폴더입니다.
- components: 각 기능별 컴포넌트들을 모아놓은 폴더입니다.
- elements : 자주 사용되는 작은 단위의 element를 재사용하기 쉽게 component화 시킨 파일들이 있는 폴더입니다.
- pages: 리액트 앱 내에서 사용되는 페이지들을 모아놓은 폴더입니다.
- shared : 페이지내에서 공통적으로 사용되는 router, themeProvider, toast를 모아놓은 폴더입니다.
- utils : 페이지내에서 재사용되는 기능들을 함수화 시켜 놓은 파일들이 있는 폴더입니다.
- utils/apis : REST API 명세서에 따라 기능별로 axios 호출 코드를 모아놓은 파일들이 존재하는 폴더입니다.
- utils/apis/api: basic / auth / form-data 별로 생성한 axios 파일들이 모여있는 폴더입니다.
- zustand: 전역 상태 관리 및 비동기 통신을 기능 별로 분리해놓은 파일들이 존재하는 폴더입니다.

### import 순서
- import 순서 : react > zustand > packages > utils > pages > components > elements > assets
- components 내부 로직파트 코드 작성 순서 : zustand > react(useState, useRef...) > 패키지 및 데이터 처리 관련 코드 > useEffect

### CSS 작성 규칙
- 색상은 globalStyle에 정해진 생상만 사용
```css
:root {
  --orange : #000000;
}
```
- CSS 코드 작성 순서
```javascript
import styled from 'styled-components';
import flex from './flex';

const Component = styled.div`
  position : ###;
  display : ###;
  #{flex({direction: '###'})};
  margin : ###;
  padding : ###;
  width : ###;
  height : ###;
  // etc...
```

### Redux
- 미들웨어 함수명 시작은 __
- toolkit 사용
- axios 사용
- CRUD 순서로 작성

# Git Flow
### git commit
- 의미없는 주석 및 console.log 삭제 후 commit
- 지정된 commit msg 사용
  - fix . message : 예상치 못한 에러, 버그 수정
  - edit : 작성된 코드를 수정할 때
  - add . message : CSS, 컴포넌트 추가
  - update . message : 전반적인 build up
  - delete . message : 파일 삭제
  - move . message : 경로 이동
  - merge . message : 병합 메세지
  - tempSave : 현재 작업중이지만 작업진행사항을 저장하고자 중간에 저장할 때

### conflict 해결
- 하루 시작 시 오늘 본인이 작성할 file명 공유
- 코딩 중 추가로 건드리게 되는 공용 file 있을 시 [ 시작 / 완료 ] 시점 공유
- 추가 라이브러리 설치 시 공유
- yarn 사용> > 1. * 