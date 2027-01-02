# 공농 · KSL-TUBE

**보고 싶은 유튜브 영상에 수어 통역이 없다면?** 링크를 입력하면 원본 영상과 한국수어 아바타를 같은 시점에 재생하는 플레이어를 만들었습니다.

**EST AI CHALLENGERS 일경험 OJT · 2026.08.31–09.29 · 4인 팀 · 유지현 [@who0oami](https://github.com/who0oami) · 팀장**

[서비스](https://ksl-tube-frontend.vercel.app) · [팀 발표 자료 발췌본 · PDF 9쪽](docs/gongnong-talk.pdf) · [화면과 프로젝트 회고](https://who0oami.github.io/projects.html#gongnong) · [손 모양 보정 실험](experiments/consonants_knn_jihyeon_v1/) · [실행 및 검증](#실행-및-검증)

## 팀장으로서 제가 기획하고 구현한 부분

| 구분 | 제가 맡은 일 |
| --- | --- |
| **서비스 기획** | 복지관 담당자와 직접 통화한 뒤 고령 농인을 주요 사용자로 정하고, 가입부터 영상 재생까지 이용 흐름을 다시 설계했습니다. 가입할 때 기본 화면과 쉬운 화면 중 하나를 고르는 방식을 제안하고 두 화면의 요구사항을 작성했습니다. |
| **배포 · Gemini** | Render에서 YouTube 자막을 가져오지 못할 때 공개 영상의 음성을 전사하고, 문장별 시간을 보정해 기존 수어 변환 과정으로 넘기는 기능을 구현했습니다. [전사 코드](backend/services/gemini_transcript_service.py) · [테스트](tests/test_transcript_fallback.py) |
| **배포 · 영상 처리** | FFmpeg로 클립을 합치는 과정을 개선하고, 완성된 MP4를 S3에 저장해 재배포 후에도 재생할 수 있도록 연결했습니다. |
| **로컬 실험 · Qwen** | Ollama로 한국어 문장을 수어 어휘 목록으로 변환하고, 방향·숫자·부정 표현이 원문과 달라진 문장만 다시 생성하도록 구현했습니다. [변환 코드](backend/services/local_llm_gloss_service.py) · [검증 테스트](tests/test_gloss_output_validation.py) |
| **로컬 실험 · mT5** | 한국어 문장과 수어 어휘 목록을 짝지어 모델을 추가 학습하고, 저장한 모델을 다시 불러와 평가하는 코드를 작성했습니다. [학습·평가 코드](ai/train_mt5_low_memory.py) |

**배포 버전의 수어 어휘 변환에는 Gemini를 사용했습니다.** Qwen과 mT5는 외부 API 의존도를 줄일 수 있을지 알아보기 위해 로컬에서 비교했습니다.

## 왜 첫 화면을 두 가지로 만들었나

팀 설문에서 응답자의 73%가 자막만으로 표정과 맥락을 이해하기 어렵다고 답했습니다. 저는 어떤 분들이 수어를 많이 사용하는지 알아보려고 복지관 담당자에게 전화했습니다. 그곳을 이용하는 어르신 중 글보다 수어가 편한 분이 많다는 이야기를 들었습니다.

수어 영상을 만들어도 첫 화면에서 원하는 영상을 찾기 어렵다면 재생까지 이어지기 어렵다고 봤습니다. 그래서 **가입 과정에서 사용자가 자신에게 편한 첫 화면을 직접 선택하는 온보딩**을 제안했습니다.

- **기본 화면**에서는 최근 변환 기록과 그룹을 한눈에 볼 수 있습니다.
- **쉬운 화면**에서는 ‘최근 시청 영상’, ‘저장한 영상’, ‘설정하기’로 바로 가는 큰 버튼 세 개를 배치했습니다.

저는 가입 절차와 화면별 기능을 서비스 요구사항 문서(PRD)에 정리했고, 팀원이 화면 디자인과 React 구현을 맡았습니다. 가입 후에도 마이페이지에서 화면을 바꿀 수 있습니다.

팀 설문에서 자막이 있어도 영상 이해에 한계가 있다고 답한 비율은 58%, 수어 콘텐츠 접근성 개선이 필요하다고 답한 비율은 65%였습니다.

## 화면 선택이 실제 서비스에 반영된 모습

가입 과정에서 관심 주제와 시청 선호를 묻고, 마지막 단계에서 두 화면을 미리 보여줍니다. 사용자가 원하는 방식을 직접 고릅니다.

![온보딩 4단계에서 쉬운 화면과 기본 화면을 고르는 모습](docs/screenshots/onboarding.png)

| 쉬운 화면 · 한 번에 한 가지 선택 | 기본 화면 · 기록과 그룹 관리 |
| :---: | :---: |
| ![최근 시청 영상과 저장한 영상, 설정을 큰 버튼으로 배치한 홈](docs/screenshots/easy.png) | ![최근 변환 기록과 내 그룹을 함께 배치한 홈](docs/screenshots/standard.png) |

[온보딩 화면 코드](frontend/src/pages/OnboardingPage.tsx) · [홈 화면 코드](frontend/src/pages/HomePage.tsx)

<details>
<summary>시연 환경과 발표 자료 범위</summary>

React 화면은 Vite로 실행하고, 계정과 시청 기록은 로컬 모의 API로 제공했습니다.

[팀 발표 자료](docs/gongnong-talk.pdf)는 원본 4, 7–11, 13–15쪽을 순서대로 발췌했습니다. 설문, MVP, 사용자별 화면 설계, 시스템 구조, Gloss 변환, 손동작 보정과 시행착오를 담았습니다.

</details>

## 손동작 보정과 영상 처리에서 개선한 점

| 문제 | 제가 내린 판단과 구현 | 확인한 결과 |
| --- | --- | --- |
| 손 모양이 비슷해도 손끝이 다른 곳을 가리킴 | KNN 후보를 적용하기 전에 관절별 방향을 비교하고 오차가 커지는 교체를 제한했습니다. | 자음 18종에서 평균 방향 오차 29.13° → 20.69° |
| 짧은 영상도 변환에 오래 걸림 | 클립 정보 조회를 줄이고 규격이 같은 클립은 재인코딩 없이 이어 붙였습니다. | 팀 개선 사항을 적용한 후 Render에서 같은 약 3분 영상의 변환 시간 약 33분 → 8분 27초 |
| 재배포 후 완성된 영상이 사라짐 | 결과 파일을 S3에 저장하고 재생 요청마다 서명된 URL을 발급하도록 연결했습니다. | [결과 저장 코드](backend/services/result_storage.py)에서 업로드와 재생 경로 분리 |

## 손 모양을 고쳤는데 방향 오차가 더 커졌다

![같은 수어 동작에 손 모양 보정을 적용한 결과 비교](https://who0oami.github.io/assets/case-study/gongnong-hand-poses.webp)

| 동일한 자음 18종에 적용한 방식 | 손가락 방향 평균 오차 |
| --- | ---: |
| 원본 키포인트 | 27.98° |
| 가까운 손 자세로 교체한 KNN | 29.13° |
| 방향 검사를 추가한 KNN | **20.69°** |

단순 KNN을 적용하자 원본보다 방향 오차가 커졌습니다. 손가락 방향은 각도로 비교하고, 수어 표현의 의미가 잘 전달되는지는 농인 사용자에게 직접 물었습니다. [실험 과정](https://who0oami.github.io/posts/knn-hand-correction.html)

## 배포 버전에서 영상 한 편이 재생되기까지

```mermaid
flowchart TD
    UI["React 플레이어 · 영상 링크 입력"] --> API["FastAPI · 변환 작업 생성"]
    API --> T{"YouTube 자막 조회 성공?"}
    T -->|예| G["Gemini로 한국어 문장을 수어 어휘로 변환"]
    T -->|차단 또는 자막 없음| A["Gemini 음성 전사 및 시간 보정"]
    A --> G
    G --> M{"사용 가능한 동작이 있는가?"}
    M -->|있음| C["S3에서 단어·문장 클립 조회"]
    M -->|없음| S["원문 자막 유지"]
    C --> V["타임라인 구성과 FFmpeg 합성"]
    S --> V
    V --> R["결과 MP4 저장과 서명 URL 발급"]
    R --> P["원본과 수어 영상 동기 재생"]
```

[모델 선택](backend/services/llm_gloss_service.py) · [영상 합성](backend/services/video_merger.py) · [결과 보관](backend/services/result_storage.py)

아바타 보정과 신규 자음 제작은 클립을 미리 준비하는 작업입니다. 사용자가 영상 링크를 넣을 때는 준비된 클립을 찾아 시간에 맞게 배치합니다.

## AI · 3D Avatar

### 손 모양 보정 데이터와 모델 실험

기존 3D 수어 데이터에서 손·신체 키포인트를 추출하고, Avatar의 손 모양이 무너지거나 프레임마다 흔들리는 문제를 줄이기 위한 보정 실험을 진행했습니다.

- 기존 3D 수어 데이터를 가공해 손 모양 보정용 데이터셋 구축
- 합성 노이즈와 실제 추출–정답 Pair 기반 손 모션 학습 데이터 제작
- BiGRU 손 모션 디노이저 학습 및 KNN 방식과 성능 비교
- 1,500개 수어 단어·약 21.6만 손 프레임 기반 KNN 손 모양 보정 구현
- 손 재검출, 좌우 손 판별, 랜드마크 스무딩과 손가락 방향·회전 보정 검증
- Baseline·KNN·최종 보정 결과를 Blender 영상으로 렌더링해 비교

BiGRU는 시계열 보정 가능성을 확인하기 위한 실험으로 진행했습니다. 제한된 데이터에서도 결과를 재현하고 비교하기 쉬운 KNN 방식을 최종 손 보정 과정에 적용했습니다.

### 미지원 자음 18종 Avatar Asset 제작

기존 약 3,000개 수어 Asset에 없던 자음 손 모양을 서비스에서 사용할 수 있도록 신규 Asset으로 제작했습니다.

- 자음 18종을 WORD3002~WORD3019 코드로 정의
- 총 1,454프레임의 키포인트를 추출하고 손 형태·방향 보정
- F10·F20 VRM Avatar 리타게팅 프로파일 적용
- Baseline/KNN/손가락 방향 보정 결과 비교
- Blender 렌더링과 프레임 보존 검증
- 키포인트 보정 → Avatar 리타게팅 → 렌더링 → 결과 검증 One-shot 자동화

관련 코드는 [KNN·자음 Avatar 실험](experiments/consonants_knn_jihyeon_v1/)에서 확인할 수 있습니다.

기술 블로그: [수어 Avatar의 손 모양을 KNN으로 보정한 과정](https://who0oami.github.io/posts/knn-hand-correction.html)

## 한국어 문장을 수어 어휘로 변환하는 두 가지 로컬 실험

배포 버전은 Gemini API로 한국어 문장을 수어 동작에 대응하는 어휘 목록(Gloss)으로 변환합니다. 영상마다 API 호출이 반복되면 비용과 사용량 제한이 문제가 될 수 있어, 저는 같은 작업을 로컬 모델로 처리할 수 있을지 실험했습니다.

### mT5 · 학습한 모델을 저장한 뒤에도 같은 방식으로 평가하기

한국어 문장을 입력으로, 대응하는 수어 어휘 목록을 정답으로 사용해 mT5를 추가 학습했습니다. 학습 과정에서 빈 결과가 나오는 경우가 있어, 저장한 모델과 토크나이저를 다시 불러와 검증 문장을 변환하도록 했습니다.

제가 작성한 평가 코드는 예측한 어휘와 정답을 비교해 문장별 F1 점수를 기록합니다. 결과가 비어 있거나 특수 토큰이 섞이면 검증을 중단하고, 평균 F1이 설정한 기준에 못 미치면 오류를 반환합니다. 학습 데이터의 양과 품질에 한계가 있어 배포에는 적용하지 않았습니다.

[학습·평가 코드](ai/train_mt5_low_memory.py) · [추론 코드](ai/mt5_gloss_service.py)

### Qwen · 원문의 의미가 달라진 문장만 다시 생성하기

Ollama에서 Qwen을 실행하고 한국수어 문법과 보유한 수어 클립을 반영해 프롬프트를 작성했습니다. 응답을 문자열 배열로 읽은 뒤 원문과 대조하는 검증 로직을 구현했습니다.

예를 들어 ‘안’이 빠지거나 수량이 바뀌어도 영상 자체는 재생됩니다. 이런 오류를 찾기 위해 방향·숫자·부정 표현을 검사하고, 문제가 있는 문장만 한 번 더 생성했습니다. 재검사에도 실패하면 영상 변환을 중단했습니다.

검증을 통과한 어휘는 조사 등을 정리한 뒤 단어·문장 클립(WORD/SEN)과 연결했습니다. 대응하는 클립이 없는 단어나 고유명사는 자막으로 남겼습니다.

[Qwen 변환](backend/services/local_llm_gloss_service.py) · [의미 검증](backend/services/gloss_output_validation.py) · [검증 사례](tests/test_gloss_output_validation.py) · [실험 기록](https://who0oami.github.io/posts/gemini-to-local-llm.html)

### 배포와 실험을 구분한 방법

[모델 선택 코드](backend/services/llm_gloss_service.py)에서 `KSL_GLOSS_PROVIDER` 값에 따라 변환 모델을 선택하도록 구현했습니다. 배포 기본값은 `gemini`이며, `local`은 Ollama/Qwen, `mt5`는 저장한 mT5 모델을 사용합니다. 이 설정은 **한국어 문장을 수어 어휘로 바꾸는 단계**에만 적용됩니다. 자막이 없을 때 음성을 전사하는 기능은 별도로 동작합니다.

## 서비스 배포와 E2E 통합

Frontend와 Backend를 각각 Vercel과 Render에 배포하고, Supabase·Gemini·YouTube·AWS S3·FFmpeg를 연결한 실제 영상 변환 과정을 검증했습니다.

~~~text
YouTube URL
  → 자막 수집 또는 Gemini 영상 전사
  → 자막 교정과 Gemini 기반 KSL Gloss 변환
  → WORD/SEN Asset 매핑
  → S3 수어 클립 조회
  → Timeline 계산과 FFmpeg 합성
  → S3 결과 저장
  → Frontend 원본·수어 영상 재생
~~~

담당한 배포 작업:

- Vercel Frontend·Render Backend 배포 설정
- Render 환경변수 기반 AWS 인증 구성
- S3 수어 클립 조회와 결과 영상 저장 연결
- 변환 Job 상태와 실패 단계별 오류 처리 검증
- 최종 MP4 생성, S3 업로드, 서명 URL 발급, Frontend 재생까지 E2E 확인
- Vercel SPA /processing 직접 접근과 새로고침 404 해결

## 주요 트러블슈팅

### 1. Render에서 YouTube 자막 조회 차단

**문제**

로컬에서는 정상적으로 가져오던 YouTube 자막이 Render에서는 RequestBlocked·IpBlocked 오류로 실패했습니다. YouTube Data API 전체의 문제가 아니라, 클라우드 서버 IP에서 youtube-transcript-api로 자막을 조회하는 경로가 차단된 상황이었습니다.

**해결**

- 기존 방식으로 한국어 자막을 먼저 조회
- IP 차단, 자막 비활성화, 자막 미제공 오류 감지
- 실패 시 공개 YouTube URL을 Gemini에 전달해 영상 음성을 직접 전사
- start, end, text 형식의 Segment를 생성하고 실제 영상 길이에 맞게 타임스탬프 보정
- 생성한 Segment를 기존 Gloss 변환·수어 영상 생성 파이프라인에 전달

**결과**

제가 구현한 [Gemini 전사 처리](backend/services/gemini_transcript_service.py)로 자막 조회가 차단되거나 자막이 없는 공개 영상도 전사에 성공하면 기존 변환 과정을 이어갈 수 있습니다. 영상 제목·설명·재생시간은 YouTube Data API로 조회합니다. [자막 차단·누락 및 전사 결과 검증 테스트](tests/test_transcript_fallback.py)

### 2. Render와 로컬의 AWS 인증 방식 차이

**문제**

로컬에서는 AWS CLI 프로필 파일을 사용했지만 Render 컨테이너에는 해당 파일이 없어 S3 수어 클립 조회가 실패했습니다.

**해결**

- 로컬에서는 AWS_PROFILE 사용 방식 유지
- Render에서는 AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_DEFAULT_REGION 환경변수 사용
- S3 클립 조회 실패와 결과 영상 업로드 실패를 서로 다른 단계의 오류로 구분

**결과**

Render에서 WORD 수어 클립 다운로드, Timeline 생성, 최종 MP4 업로드와 서명 URL 발급까지 정상 동작하는 것을 확인했습니다.

### 3. FFmpeg 영상 합성 병목

**문제**

Render 무료 인스턴스의 제한된 CPU·메모리 환경에서 약 3분 영상을 변환하는 데 약 33분이 걸렸습니다. 개별 클립을 반복해서 분석·재인코딩하고 FFmpeg를 여러 번 실행하는 과정이 주요 병목이었습니다.

**해결**

- 인접한 수어 구간을 묶어 FFmpeg 실행 횟수 축소
- 표준화된 1080p·30fps 클립은 재인코딩하지 않고 concat copy 적용
- FFprobe 결과, 정규화 클립, Idle 영상을 캐시해 중복 처리 제거
- FFprobe 패킷 전체 조회 제거
- FFmpeg 스레드·preset·timeout을 무료 인스턴스 환경에 맞게 조정
- 렌더링 동시 실행을 1개로 제한해 메모리 초과 방지

**결과**

Render 512MB 환경에서 같은 3분 영상을 변환하는 시간이 약 33분에서 **8분 27초**로 줄었습니다.

### 4. Render 재배포 후 결과 영상 404

**문제**

완성된 MP4를 Render 로컬 디스크에만 저장해 재배포나 재시작 후 파일이 사라졌습니다. DB에는 작업이 COMPLETED로 남지만 영상 재생은 404로 실패할 수 있었습니다.

**해결**

- 완성 영상을 S3 results/{job_id}.mp4에 업로드
- Backend 영상 API에서 S3 서명 URL을 생성해 리다이렉트
- S3 업로드 실패를 RESULT_STORAGE 단계 오류로 분리
- 업로드 완료 후 Render의 임시 결과 파일 삭제

**결과**

Render가 재배포되더라도 기존 결과 영상을 계속 재생할 수 있게 했습니다. 실제 배포 환경에서 MP4 업로드, Backend 307 리다이렉트, 최종 video/mp4 응답까지 확인했습니다.

### 5. Vercel /processing 새로고침 404

**문제**

React Router의 Client-side route에 직접 접근하거나 새로고침하면 Vercel이 실제 파일을 찾으려 해 404를 반환했습니다.

**해결 및 결과**

Vercel rewrite 설정으로 모든 경로를 index.html에 연결해 SPA Router가 경로를 처리하도록 수정했습니다. 배포 환경에서 변환 페이지를 새로고침해도 화면과 Job 조회가 이어지는 것을 확인했습니다.

기술 블로그: [Render 무료 서버에서 FFmpeg를 4배 빠르게 만들기](https://who0oami.github.io/posts/render-ffmpeg.html)

## 작업 결과

| 구분 | 결과 |
| --- | --- |
| 영상 변환 시간 · 팀 성과 | 약 33분 → **8분 27초** |
| 신규 수어 Asset | 미지원 자음 **18종** 제작 |
| KNN 기준 데이터 | 수어 1,500단어·손 프레임 약 21.6만 개 |
| 자음 검증 데이터 | 18종·총 1,454프레임 |
| 배포 연동 | Vercel · Render · Supabase · Gemini · AWS S3 |
| 결과 보존 | S3 영구 저장 및 서명 URL 재생 |

## 사용 기술

| 영역 | 기술 |
| --- | --- |
| 배포 · AI | Gemini API (음성 전사, 수어 어휘 변환) |
| 로컬 모델 실험 | Ollama/Qwen, mT5 |
| Motion 보정 | BiGRU, KNN, MediaPipe |
| 3D Avatar | Blender, VRM, Python 자동화 |
| Frontend | React 19, TypeScript, Vite, React Router |
| Backend | FastAPI, SQLAlchemy, Alembic |
| Video | FFmpeg, ffprobe |
| Infra | Vercel, Render, Supabase PostgreSQL, AWS S3, Docker |

## 저장소에서 확인할 수 있는 작업

~~~text
Gongnong/
├── ai/                                      # mT5 학습·평가·추론
├── experiments/
│   ├── consonants_knn_jihyeon_v1/          # KNN 손 보정·자음 Avatar
│   └── local_llm_validation/                # Local LLM·S3 연결 검증
├── backend/services/
│   ├── gemini_transcript_service.py         # Gemini 영상 전사 Fallback
│   ├── llm_gloss_service.py                 # Gloss provider 선택
│   ├── result_storage.py                    # 결과 MP4 S3 저장
│   └── video_merger.py                      # FFmpeg 합성 최적화
├── frontend/vercel.json                     # SPA 새로고침 404 해결
└── tests/                                   # 변환·저장·Fallback 검증
~~~

## 실행 및 검증

서버와 프런트엔드는 각각 저장소 루트에서 시작합니다. 전체 변환에는 S3 수어 클립과 외부 서비스 설정이 필요합니다. 모델 가중치와 원본 학습 영상은 별도로 준비하세요.

환경변수는 [.env.example](.env.example)과 [frontend/.env.example](frontend/.env.example)에 정리되어 있습니다.

~~~bash
# Backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp -n .env.example .env
alembic upgrade head
cd backend
uvicorn main:app --reload
~~~

~~~bash
# Frontend
cd frontend
cp -n .env.example .env.local
npm install
npm run dev
~~~

Backend 테스트:

~~~bash
DATABASE_URL=sqlite:// JWT_SECRET=unit-test-only-not-a-real-secret \
python -m unittest discover -s tests -v
~~~

Frontend 검증:

~~~bash
cd frontend
npm run build
node --test tests/synchronizedPlayback.test.mjs
~~~
