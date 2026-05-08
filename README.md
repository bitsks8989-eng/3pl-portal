# 3PL 고객 포털

3PL(물류 중개 및 풀필먼트) 서비스를 이용하는 고객사를 위한 주문 관리 및 통계 웹 서비스입니다.

## 기술 스택

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Auth**: Supabase Auth
- **Database**: Supabase PostgreSQL
- **Charts**: Recharts
- **Icons**: Lucide React

## 주요 기능

### 고객 서비스 페이지
- 이메일/비밀번호 로그인 (Supabase Auth)
- Packiyo API 연동을 통한 주문 데이터 조회
- 주문 상태별 리스트 조회 (대기중, 처리중, 배송중, 배송완료, 취소)
- 일별 주문량 및 배송 상태 통계 시각화 (차트)
- 배송지 주소 등 주문 정보 수정

### 관리자(Admin) 페이지
- 관리자 로그인 및 권한 관리
- 고객사 계정 생성
- 고객 정보 및 비밀번호 수정
- 고객별 Packiyo 연동 식별자 관리

## 프로젝트 구조

```
src/
├── app/
│   ├── api/
│   │   ├── admin/reset-password/    # 관리자 비밀번호 재설정 API
│   │   └── orders/[id]/             # 주문 수정 API
│   ├── admin/
│   │   ├── login/                   # 관리자 로그인 페이지
│   │   ├── page.tsx                 # 관리자 대시보드
│   │   └── AdminClient.tsx          # 관리자 클라이언트 컴포넌트
│   ├── dashboard/
│   │   ├── page.tsx                 # 고객 대시보드 (Server Component)
│   │   └── DashboardClient.tsx      # 대시보드 클라이언트 컴포넌트
│   ├── login/
│   │   └── page.tsx                 # 고객 로그인 페이지
│   ├── page.tsx                     # 루트 (로그인으로 리다이렉트)
│   ├── layout.tsx                   # 루트 레이아웃
│   └── globals.css                  # 전역 스타일
├── lib/
│   ├── supabase/
│   │   ├── client.ts                # 클라이언트용 Supabase 클라이언트
│   │   ├── server.ts                # 서버용 Supabase 클라이언트
│   │   └── middleware.ts            # 세션 미들웨어
│   └── packiyo/
│       └── api.ts                   # Packiyo API 클라이언트
├── types/
│   └── index.ts                     # TypeScript 타입 정의
└── middleware.ts                    # Next.js 미들웨어 (인증/권한)
```

## 설치 및 실행

### 1. 의존성 설치
```bash
npm install
```

### 2. 환경 변수 설정
`.env.local` 파일을 생성하고 다음 값을 설정합니다:

```bash
# Supabase 설정
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Packiyo API 설정
PACKIYO_API_URL=https://api.packiyo.com
PACKIYO_API_TOKEN=your_packiyo_api_token
```

### 3. 데이터베이스 설정
`DATABASE.md` 파일의 SQL 스크립트를 Supabase에서 실행하여 테이블을 생성합니다.

### 4. 개발 서버 실행
```bash
npm run dev
```

### 5. 프로덕션 빌드
```bash
npm run build
```

## 페이지 구성

| 경로 | 설명 |
|------|------|
| `/login` | 고객 로그인 페이지 |
| `/dashboard` | 고객 대시보드 (주문 조회, 통계) |
| `/admin/login` | 관리자 로그인 페이지 |
| `/admin` | 관리자 대시보드 (고객사 관리) |

## 환경 변수 안내

| 변수명 | 설명 | 필수 |
|--------|------|------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 프로젝트 URL | O |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase 익명 키 | O |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase 서비스 롤 키 (관리자 기능용) | O |
| `PACKIYO_API_URL` | Packiyo API 엔드포인트 | O |
| `PACKIYO_API_TOKEN` | Packiyo API 접근 토큰 | O |

## 라이선스

Private - 외주 프로젝트용
