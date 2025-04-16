# 문제점:
CORS 에러: 클라이언트 사이드에서 외부 서버(API)에 직접 요청을 보낼 때, 다른 출처에서 데이터를 가져오므로 CORS(Cross-Origin Resource Sharing) 오류가 발생할 수 있습니다. 이는 보안상의 이유로 브라우저가 다른 도메인에서 오는 요청을 제한하기 때문입니다.

서버-to-서버 요청: 클라이언트에서 직접 외부 API에 요청을 보낼 수 없는 상황에서, 서버-to-서버로 데이터를 요청할 수 있도록 해야 했습니다.

# 해결책:
API 요청을 서버 사이드로 이동: `app/api/route.js` 파일을 생성하여 클라이언트가 요청한 데이터를 서버 측에서 요청하고 처리하도록 했습니다. 이렇게 함으로써 CORS 오류를 피할 수 있었습니다.

클라이언트에서 app/api/route.js로 요청을 보내면, 서버에서 외부 API에 데이터를 요청하고, 그 결과를 클라이언트로 반환합니다. 서버 사이드에서 요청을 보내면 CORS 문제는 발생하지 않습니다.

서버에서 데이터를 받아 클라이언트로 전달: 클라이언트에서는 app/api/route.js에 요청을 보내고, 그 결과를 반환받아 클라이언트에서 사용합니다. 이 과정에서 **동일 출처 정책(Same-Origin Policy)**을 따르므로, CORS 오류 없이 데이터를 사용할 수 있습니다.

# 요약:
문제점: 클라이언트에서 외부 API에 직접 요청하면 CORS 오류가 발생.

해결책: app/api/route.js 파일을 사용하여 서버 사이드에서 외부 API 요청을 처리하고, 클라이언트에 데이터를 반환함으로써 CORS 오류를 해결.

# 전체 코드
- app/api/route.js
```jsx
// app/api/route.js
export async function POST(req) {
  const { username, password } = await req.json(); // 클라이언트에서 보낸 JSON 요청 파싱

  try {
    // 외부 백엔드 API로 로그인 요청
    const response = await fetch("http://192.168.1.8:8080/api/auth/login", {
      method: "POST",
      headers: {
        "Content-Type": "application/x-www-form-urlencoded",
      },
      body: new URLSearchParams({ username, password }).toString(),
      credentials: "include", // 쿠키 필요 시
    });

    if (!response.ok) {
      throw new Error("로그인 실패");
    }

    const data = await response.json();
    return new Response(JSON.stringify(data), { status: 200 }); // 로그인 성공 시 응답 반환
  } catch (error) {
    return new Response(JSON.stringify({ error: "서버 요청 실패" }), {
      status: 500,
    }); // 서버 요청 실패 시 에러 응답 반환
  }
}
```
- app/login.jsx
```jsx
"use client";
import { useState } from "react";
import Image from 'next/image';
import styles from "./page.module.scss";

export default function Login() {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  const handleSubmit = async (event) => {
    event.preventDefault();

    try {
      const response = await fetch("/api", {  // app/api/route.js 경로로 요청
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ username, password }),
      });

      if (!response.ok) {
        throw new Error("로그인 실패");
      }

      const data = await response.json();
      console.log("로그인 성공:", data);

      // 로그인 성공 후 처리
    } catch (error) {
      setError("아이디 또는 비밀번호가 올바르지 않습니다.");
    }
  };

  return (
    <div className={styles.container}>
      <h2>
        <Image src="/logo.png" alt="페이즘" width={152} height={86} />
      </h2>
      <form className={styles.container__form} onSubmit={handleSubmit}>
        <div className={styles.container__form__content}>
          <label htmlFor="id">아이디</label>
          <input
            type="text"
            id="id"
            value={username}
            onChange={(e) => setUsername(e.target.value)}
            required
          />
        </div>
        <div className={styles.container__form__content}>
          <label htmlFor="password">비밀번호</label>
          <input
            type="password"
            id="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            required
          />
        </div>
        <div className={styles.container__form__content}>
          <label>
            <input type="checkbox" id="rememberMe" name="rememberMe" />
            로그인 기억하기
          </label>
        </div>

        <button type="submit">로그인</button>
        {error && <p style={{ color: "red" }}>{error}</p>}
      </form>
    </div>
  );
}
```
