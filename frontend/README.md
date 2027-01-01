# 공농 · React 프런트엔드

유튜브 링크를 입력하고 변환이 끝나면 원본과 한국수어 아바타 영상을 함께 재생합니다. 사용자는 온보딩에서 쉬운 화면과 기본 화면 중 하나를 고를 수 있습니다.

[서비스와 실행 화면](../README.md) · [화면 경로](src/App.tsx) · [온보딩](src/pages/OnboardingPage.tsx)

## 실행

저장소 루트에서 실행합니다.

```bash
cd frontend
npm install
cp -n .env.example .env.local
npm run dev
```

백엔드를 따로 실행한다면 `.env.local`의 `VITE_API_BASE_URL`에 API 기본 주소를 지정합니다. 비워 두면 현재 웹 페이지와 같은 출처로 요청합니다. [백엔드 설정](../README.md#실행-및-검증)

## 주요 페이지

| Route | Page | 역할 | 접근 조건 |
|---|---|---|---|
| `/` | LandingPage | 서비스 소개 | 공개 |
| `/login` | LoginPage | 로그인 | 공개 |
| `/onboarding` | OnboardingPage | 초기 설정 (이름/연령대/관심사/화면 모드) | 인증 |
| `/home` | HomePage | 유튜브 URL 입력, 변환 시작 | 인증 + 온보딩 |
| `/processing` | ProcessingPage | 변환 진행률 / 실패 UI | 인증 + 온보딩 |
| `/player` | PlayerPage | 원본·수어 영상 동기화 재생 | 인증 + 온보딩 |
| `/history` | HistoryPage | 변환 기록, 그룹 관리 | 인증 + 온보딩 |
| `/mypage` | MyPage | 프로필/설정, 로그아웃 | 인증 + 온보딩 |
| `*` | - | `/`로 리다이렉트 | - |

## 영상 변환과 재생

1. [인증 클라이언트](src/api/auth.ts)가 로그인한 사용자의 정보와 온보딩 완료 여부를 확인합니다.
2. [영상 API](src/api/video.ts)가 `POST /translate/jobs`로 변환을 요청합니다.
3. [변환 상태 관리](src/hooks/useConvertJob.ts)에서 작업 ID로 `GET /translate/jobs/{jobId}`를 2초 간격으로 호출합니다.
4. [플레이어](src/pages/PlayerPage.tsx)는 현재 작업 결과 또는 시청 기록에서 영상 URL을 찾아 원본과 수어 영상을 동기화합니다.
5. [VideoContext](src/state/VideoContext.tsx)는 [시청 기록 API](src/api/history.ts)를 통해 변환 기록과 그룹을 조회하고 관리합니다.

## 빌드와 재생 테스트

`frontend/`에서 실행합니다.

```bash
npm run build
node --test tests/synchronizedPlayback.test.mjs
npm run preview
```

<details>
<summary>초기 설계 다이어그램</summary>

[사용자 흐름](./docs/diagrams/user-flow.png) · [영상 변환](./docs/diagrams/video-pipeline.png) · [상태 관리](./docs/diagrams/state-management.png) · [백엔드 연동](./docs/diagrams/backend-integration.png)

</details>
