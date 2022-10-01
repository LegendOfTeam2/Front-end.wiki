  📄 유저 피드백 – 유저 테스트 진행 결과 📄

## 📑 피드백 결과
<img width="205" alt="스크린샷 2022-10-01 오후 3 42 56" src="https://user-images.githubusercontent.com/108949232/193396504-d666ee77-706e-4afe-b4e4-b7baadb8f600.png">

---

### 🔄 개선 사항 - 

<img width="1015" alt="스크린샷 2022-10-01 오후 3 49 00" src="https://user-images.githubusercontent.com/108949232/193396735-8dd0fe16-acc9-4ac8-a60b-aae245f76143.png">

***

<img width="1065" alt="스크린샷 2022-10-01 오후 4 00 08" src="https://user-images.githubusercontent.com/108949232/193397275-64072e7e-b718-4cad-995d-fc5e501cc30e.png">


## 증상
- 게시글을 수정 했지만 인식이 안되고  x 버튼을 눌러도 나가지지 않습니다(화면이 멈추는 현상) 

## 원인
- form에 submit이 중첩이 중첩이 되서 같이 인식하여 오류가 발생했습니다.

## 해결 방안
- type을 submit에서 button으로 교체하여 submit이 중첩되는걸 modifyPostHandle이라는 함수를 만들아 따로 관리하여 중첩되는걸 막았습니다.

## 📑 피드백 결과
<img width="568" alt="스크린샷 2022-10-01 오후 4 11 32" src="https://user-images.githubusercontent.com/108949232/193397689-affdc626-195a-46ae-913d-221ca8550e2e.png">

---
&nbsp;
### 🔄 개선 사항 
<img width="289" alt="스크린샷 2022-10-01 오후 4 14 37" src="https://user-images.githubusercontent.com/108949232/193397814-fc75edee-2da6-416c-b212-e74060457a71.png">

## 해결 방안 

- img Div 안에 버튼에 위치와 크기를 개선하여 누르면 main page로 넘어갈 수 있게했습니다.

## 📑 피드백 결과

<img width="527" alt="스크린샷 2022-10-01 오후 5 43 55" src="https://user-images.githubusercontent.com/108949232/193401153-ba87d744-8f88-4fed-8673-45e337c96275.png">

---

### 🔄 개선 사항 

<img width="154" alt="스크린샷 2022-10-01 오후 5 45 45" src="https://user-images.githubusercontent.com/108949232/193401243-6361b68d-7813-48b6-bc14-fac6ebaa655f.png">

***

<img width="196" alt="스크린샷 2022-10-01 오후 5 32 55" src="https://user-images.githubusercontent.com/108949232/193401171-18eae9a8-65e8-4b12-bc33-a840b214986c.png">



## 증상
- 이미지를 올렸을때 아이콘 하고 텍스트가 보기 불편해보입니다.

## 해결 방안
- 아이콘과 텍스트를 drag and drop 이랑 직접 클릭하여 파일 업로드 할 수 있다는걸 보여주는 방법으로 개선
- UI를 조금더 유저 친화적으로 바꿔 주었습니다.
