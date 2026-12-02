tailwindcss-3.4.17.min.js
- 출처: https://cdn.tailwindcss.com/3.4.17 (Tailwind CSS Play CDN 빌드, 버전 고정)
- 받은 날: 2026-12-02
- 크기: 407,279 bytes
- sha384: sha384-igm5BeiBt36UU4gqwWS7imYmelpTsZlQ45FZf+XBn9MuJbn4nQr7yx1yFydocC/K
- 라이선스: MIT (Tailwind Labs, https://tailwindcss.com)
- 왜 저장소에 넣었나: cdn.tailwindcss.com은 CORS(Access-Control-Allow-Origin) 응답 헤더를 주지 않아
  SRI(integrity + crossorigin)를 붙이면 브라우저가 파일을 거부한다. 외부 변조 위험을 없애고
  사이트가 항상 같은 파일로 뜨도록 같은 출처에서 내려준다.
- 갱신 방법: 새 버전 파일을 받아 이 자리에 넣고 index.html의 <script src="vendor/..."> 이름과
  위 sha384를 함께 바꾼다. (내려받은 파일이 위 지문과 다르면 바꾸지 말고 원인을 확인한다.)
