QR 코드 스캔 시 "Do you want to download confirmPayment?" 메시지가 뜨는 문제에 대한 원인과 해결 방법 요약

❗ 문제
QR 코드를 스캔하면 브라우저가 confirmPayment 경로의 응답을 파일로 다운로드하려고 시도하면서
"Do you want to download confirmPayment?"라는 메시지가 뜨는 현상이 발생합니다.

✅ 원인
백엔드에서 confirmPayment API의 Content-Type 헤더가 올바르게 설정되어 있지 않아,
브라우저가 HTML 페이지로 인식하지 않고 파일로 다운로드하려고 하기 때문입니다.

✅ 해결 방법 (백엔드 코드 수정)
confirmPayment 응답의 Content-Type을 HTML로 명시해야 합니다.

📌 TypeScript/Node.js에서 직접 응답 설정 시:
res.setHeader("Content-Type", "text/html; charset=utf-8");
📌 Express.js 사용 시:
res.type('html');  // Content-Type을 'text/html'로 자동 설정

