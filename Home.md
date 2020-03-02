## Codebase
프로토타입이기 때문에 create-react-app(typescript) 기반으로 필요한 라이브러리만 몇 개 추가하였습니다.
<br>
<br>
## 브라우저 지원
Html5 스펙 중 Canvas, Blob 을 사용하기 때문에 IE 10 이상 지원 가능합니다.

모바일 지원 가능하나 일부 브라우저(ex. 라인 자체 브라우저 화면) 지원 불가합니다. <br>
라인브라우저의 경우 브라우저 내에서 URL 변경이 불가능하여 클라이언트만으로 다운로드 지원이 불가능. 서버 지원 필요.  
<br>
<br>
## 미리보기 화면  
Object 태그 추가하는 방식으로 SVG 를 바로 화면에 보여주는 방식을 사용하였습니다.
<br>
<br>
## 이미지 저장
버튼 누르면 PNG -> Canvas(hidden) 에 렌더링 -> Canvas를 Blob 형태로 바꾸어 이미지로 저장 합니다. <br>
Konva 라이브러리 활용. <br>
이미지 저장 관련 기능은 Canvas 컴포넌트에 구현 
<br>
<br>
## Konva
이미지를 캔버스 위에 뿌려주거나 캔버스를 Blob 파일로 바꿔줄 수 있는 라이브러리.

Stage, Layer 개념이 있어서 그 위에 그린다. 
https://konvajs.org/
<br>
<br>
## FileSaver.js
Blob 데이타를 파일로 변환하여 다운로드 해주는 라이브러리
https://www.npmjs.com/package/file-saver
<br>
<br>
## 미리보기 페이지
미리보기 페이지 : https://940xs.csb.app/

미리보기 페이지 (with editor) : https://codesandbox.io/s/recursing-cohen-940xs?fontsize=14&hidenavigation=1&theme=dark