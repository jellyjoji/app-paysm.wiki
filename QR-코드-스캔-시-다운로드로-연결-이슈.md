✅ 문제
QR 코드를 스캔하면 "Do you want to download confirmPayment?" 메시지가 뜨는 현상.

✅ 원인
잘못된 URL 주소를 사용한 것입니다. BASE URL 대신, 사용자 브라우저의 origin 주소를 사용해야 합니다. BASE URL이 잘못 적용되어, 응답이 파일 다운로드로 처리되고 있습니다.

✅ 해결 방법
payLink URL을 수정하여 브라우저의 origin 주소를 적용해야 합니다. 다음과 같이 window.location.origin을 사용하여 정확한 URL을 생성합니다:

```jsx
const payLink = useMemo(() => {
  const origin = typeof window !== 'undefined' ? window.location.origin : '';
  return `${origin}/qrPayment/${id}/confirmPayment`;
}, [id]);
```

📌 설명
window.location.origin은 현재 페이지의 도메인 및 프로토콜을 반환하여, 사용자의 브라우저 origin을 기준으로 정확한 경로를 생성합니다.

이를 통해 잘못된 BASE URL을 수정하고, 정상적으로 API 요청이 처리되도록 합니다.