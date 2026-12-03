# BUTILL_WEB

소상공인 경영 리스크 관리 서비스 **버틸(BUTILL)**의 웹 분석 화면입니다.
버틸 앱에서 입력한 경영정보를 넓은 화면에서 자세히 분석합니다.

- 배포 사이트: https://butill-web.vercel.app
- 팀 저장소: [BUTILL/BUTILL_WEB](https://github.com/BUTILL/BUTILL_WEB)
- 백엔드: [BUTILL/BUTILL_BE](https://github.com/BUTILL/BUTILL_BE)

## 기술 스택

React 19, Vite 8, TypeScript(TSX), Supabase Auth, ESLint, Vercel

## 화면

| 주소 | 화면 | 사용하는 API (`/api/v1` 생략) |
|---|---|---|
| `/`, `/intro` | 서비스 소개 | — |
| `/login` | 로그인 | Supabase Auth |
| `/signup` | 회원가입과 매장 등록 | Supabase Auth, `POST /stores` |
| `/home` | 현금흐름 분석 | `GET /stores`, `GET /stores/{id}/finances`, `GET /stores/{id}/monthly-records`, `POST /analyses/preview` |
| `/report` | 분석 보고서 | `/home`과 같음 |
| `/simulation` | 자금 시뮬레이션 | `/home`과 같음. 시나리오는 브라우저에서 계산 |
| `/raw-materials` | 원재료비 분석 | `GET /ingredient-prices`, `GET /stores`, `GET /stores/{id}/ingredient-costs` |
| `/tax` | 세금 관리 | `GET /stores`, `GET /stores/{id}/tax-settings` |
| `/support` | 지원사업 | `GET /support-programs` |

분석 화면은 로그인한 계정의 첫 번째 매장을 보여 줍니다. 로그인하지 않으면 로그인 화면으로 이동합니다.

### 실적과 예측

월별 실적이 있으면 실적 뒤에 예측을 이어 붙입니다. 예측은 경영정보로 계산한 달을 쓰고, 이어지지 않거나 모자라는 달은 최근 실적 최대 3개월의 평균으로 채웁니다.

- **현금흐름 그래프**: 최근 실적(최대 6개월)과 예측을 합쳐 12개월
- **캐시런웨이(버틸 기간)**: 그래프 범위와 별개로 예측 12개월까지 보고 판정
- **시뮬레이션**: 기본·낙관·비관 시나리오마다 기간별 매출·원재료비·고정비 변동률을 정해 비교

월별 실적이 없으면 경영정보로 계산한 예측만 보여 줍니다.

## 로컬 실행

Node.js 22.18 이상(22.x) 또는 24 이상을 씁니다. 테스트가 TypeScript 파일을 바로 읽습니다.

```bash
npm install
cp .env.example .env.local   # 값 채우기
npm run dev                  # http://localhost:5173
```

백엔드 없이 화면만 보려면 `.env.local`에 `VITE_DEMO_ONLY=true`를 넣습니다.

| 환경변수 | 설명 |
|---|---|
| `VITE_API_URL` | 백엔드 주소. 로컬은 `http://127.0.0.1:8000` |
| `VITE_SUPABASE_URL` | Supabase 프로젝트 주소 |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase **publishable 키만**. secret 키는 절대 넣지 않습니다 |
| `VITE_DEMO_ONLY` | `true`면 백엔드 없이 체험 모드로만 동작합니다(아래 참고) |

`VITE_` 값은 빌드 결과에 그대로 들어가 브라우저에 공개됩니다. 공개해도 되는 값만 넣습니다.
백엔드 `.env`의 `BUTILL_CORS_ORIGINS`에 웹 주소(예: `http://localhost:5173`)가 있어야 API를 호출할 수 있습니다.

## 체험 모드

로그인 없이 예시 데이터로 화면을 둘러보는 모드입니다. 체험 중에는 백엔드를 호출하지 않습니다.
소개·로그인·회원가입 화면의 **로그인 없이 둘러보기**로 들어가고, 상단바에 "체험 모드"가 표시됩니다. 프로필 메뉴의 **체험 끝내기**로 나갑니다.

| 화면 | 예시 데이터 |
|---|---|
| 현금흐름, 보고서, 시뮬레이션 | `src/data/demoAnalysis.ts`의 예시 실적 6개월 |
| 원재료비, 세금 | `src/data/demoSnapshot.ts`에 저장한 백엔드 응답(2026-11-17) |
| 지원사업 | 가짜 공고를 만들지 않고 기업마당 링크만 안내 |

`VITE_DEMO_ONLY=true`로 빌드하면 누구나 바로 체험 모드이고 로그인·회원가입은 닫힙니다. 백엔드를 배포하기 전 Vercel에 올릴 때 씁니다.

## 폴더 구조

```
src/
├── tsx/    # 화면 컴포넌트, App.jsx(주소별 화면 연결), main.jsx(시작점)
├── css/    # 화면별 스타일
├── api/    # 백엔드·Supabase 호출, 응답 변환, 실적·예측·시나리오·위험 원인 계산
├── data/   # 화면 데이터 형식, 체험 모드 데이터, 로그인 세션
└── assets/ # 이미지
tests/      # 계산 테스트, 브라우저 테스트
public/     # 글꼴, 아이콘
```

백엔드 응답은 `src/api/mappers.ts`에서 화면 형식으로 바꿉니다.

## 검사

```bash
node --test tests/cashFlow.test.mjs tests/localAnalysis.test.mjs
npm run build
npm run lint
```

## 배포 (Vercel)

1. Vercel에서 `BUTILL/BUTILL_WEB` 레포를 가져옵니다. 설정은 `vercel.json`에 있습니다(Vite, `dist`, 모든 경로를 `index.html`로).
2. 환경변수를 넣습니다.
   - **백엔드 없이:** `VITE_DEMO_ONLY=true` 하나만 넣습니다.
   - **백엔드 배포 후:** `VITE_DEMO_ONLY`를 지우고 `VITE_API_URL`(**HTTPS 백엔드 주소**), `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`를 넣은 뒤 다시 배포합니다. 배포 주소는 백엔드 `BUTILL_CORS_ORIGINS`에 추가합니다.

팀 저장소에서는 `main`이 배포 브랜치입니다. 작업은 `develop`에서 `feature/*` 브랜치를 따서 PR로 합칩니다.

## 라이선스

[MIT](LICENSE)
