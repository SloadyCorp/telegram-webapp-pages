# tg-webapp-pages

텔레그램 봇이 여는 미니 앱 정적 페이지 모음 (GitHub Pages 로 공개).

- `datetime-picker.html`: 휴대폰 기본 달력과 시계로 날짜와 시각을 골라 봇에게 돌려준다 (`Telegram.WebApp.sendData`).
  봇이 답장 키보드의 web_app 단추로 연다. 주소 뒤 값과 돌려주는 값은 파일 머리 주석에 있다.

페이지는 아무 서버에도 접속하지 않고 비밀값이나 회사 정보를 담지 않는다. 돌려받은 값의 처리(표 확인, 값 검증)는 봇 쪽 처리기가 한다.
