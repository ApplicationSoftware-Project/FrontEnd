# 🧾 No More Receipts — Desktop Client

> 영수증을 업로드하고, AI 추천 카테고리를 확인·확정하고, 지출을 차트로 보는 Windows 데스크톱 앱

![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![WinForms](https://img.shields.io/badge/WinForms-Windows-0078D4?logo=windows&logoColor=white)
![LiveCharts2](https://img.shields.io/badge/LiveCharts2-2.0-FF6F00)
![License](https://img.shields.io/badge/license-MIT-green)

No More Receipts의 클라이언트 애플리케이션입니다. [백엔드(AppDevelop)](https://github.com/ApplicationSoftware-Project/AppDevelop)의 REST API와 통신하며, 사이드바로 화면을 오가는 대시보드형 UI를 제공합니다.

> 프로젝트 소개: [ApplicationSoftware-Project](https://github.com/ApplicationSoftware-Project)

<br>

## ✨ 주요 화면 & 기능

| 화면 | 기능 |
| --- | --- |
| **로그인 / 회원가입** | 이메일·비밀번호 로그인, 회원가입. 로그인 후 JWT를 메모리에 보관 |
| **영수증 업로드** | `jpg · jpeg · png · webp` 이미지 선택 → 백엔드 OCR + AI 분석 요청 |
| **결과 확인 · 수정** | 업로드한 이미지와 AI 추천 카테고리를 함께 표시. 상호명·금액·날짜를 고친 뒤 카테고리 확정 |
| **Overview** | 이번 달 지출 합계, 최근 등록한 영수증 5건. 행을 클릭하면 조회 화면으로 이동 |
| **영수증 조회** | 월별 필터, 영수증 목록·상세·원본 이미지, 인라인 수정, 삭제 |
| **통계** | LiveCharts2로 **월별 · 일별 · 카테고리별** 지출 차트 |
| **설정** | 프로필 수정, 비밀번호 변경, 로그아웃 |

### 구현 포인트
- **자동 토큰 갱신**: `TokenRefreshService`가 Access Token 만료 60초 전에 Refresh Token으로 갱신합니다.
- **로컬 시간 기준 집계**: 백엔드 월별 추이는 UTC 기준이라 월초 영수증이 전월로 밀리는 문제가 있어, 통계·Overview 화면은 로컬 시간 기준으로 직접 집계합니다.
- **공통 테마**: `UI/AppTheme.cs`에 색상 팔레트를 모아 모든 화면에 같은 스타일을 적용했습니다.

<br>

## 🖼️ 화면 설계 (와이어프레임)

| 로그인 | 영수증 업로드 |
| --- | --- |
| <img src="screenshots/design_page-0001.jpg" width="400"/> | <img src="screenshots/design_page-0003.jpg" width="400"/> |

전체 설계 문서: [`screenshots/design.pdf`](screenshots/design.pdf)

<br>

## 🛠️ Tech Stack

| 분류 | 사용 기술 |
| --- | --- |
| Framework | .NET 10 (`net10.0-windows`), Windows Forms |
| Chart | LiveChartsCore.SkiaSharpView.WinForms 2.0.2 |
| HTTP | `HttpClient` + `System.Net.Http.Json` |
| Auth | JWT Bearer (Access / Refresh Token) |

<br>

## 📁 프로젝트 구조

```
FrontEnd/
├── receipt_project_front/
│   ├── Program.cs              # 진입점 (로그인 → 메인 루프)
│   ├── LoginForm.cs            # 로그인
│   ├── RegisterForm.cs         # 회원가입
│   ├── MainForm.cs             # 사이드바 + 페이지 전환
│   ├── Pages/
│   │   ├── UploadPage.cs       # 영수증 업로드
│   │   ├── EditPage.cs         # AI 결과 확인 · 수정 · 확정
│   │   ├── OverviewPage.cs     # 이번 달 요약
│   │   ├── ReceiptBrowserPage.cs # 영수증 조회
│   │   ├── AnalyticsPage.cs    # 통계 차트
│   │   └── SettingsPage.cs     # 설정
│   ├── Services/
│   │   ├── ApiClient.cs        # HttpClient, Base URL
│   │   ├── AuthApi.cs          # /api/auth/*
│   │   ├── ReceiptApi.cs       # /api/receipts/*, /api/analysis/*
│   │   ├── TokenRefreshService.cs
│   │   └── AppState.cs         # 로그인 세션 상태
│   ├── Models/                 # API DTO
│   └── UI/AppTheme.cs          # 색상 테마
├── screenshots/                # 화면 설계
└── receipt_project_front.slnx
```

<br>

## 🚀 Getting Started

### 사전 준비
- Windows 10 / 11
- [.NET SDK 10](https://dotnet.microsoft.com/download)
- `.slnx` 솔루션을 지원하는 Visual Studio (선택)
- **실행 중인 백엔드 서버**: [AppDevelop](https://github.com/ApplicationSoftware-Project/AppDevelop) README를 참고해 먼저 실행하세요.

### 실행
```bash
git clone https://github.com/ApplicationSoftware-Project/FrontEnd.git
cd FrontEnd
dotnet run --project receipt_project_front
```
또는 Visual Studio에서 `receipt_project_front.slnx`를 열고 F5로 실행합니다.

### 설정
| 항목 | 위치 | 기본값 |
| --- | --- | --- |
| 백엔드 주소 | `Services/ApiClient.cs` → `ApiConfig.BaseUrl` | `https://localhost:65289` |
| 로그인 건너뛰기 (개발용) | `Program.cs` → `LOGIN_FLAG` | `false` |

> ⚠️ 개발 편의를 위해 `ApiClient`가 localhost의 자체 서명 인증서를 신뢰하도록 설정되어 있습니다. 배포 전에는 이 설정을 제거해야 합니다.

<br>

## 🔗 사용하는 API

| 기능 | Endpoint |
| --- | --- |
| 인증 | `POST /api/auth/login` · `register` · `refresh` · `revoke` |
| 내 정보 | `GET /api/auth/me`, `PUT /api/auth/me/profile` · `password` · `notifications` |
| 영수증 | `POST /api/receipts/upload`, `GET /api/receipts/`, `GET /api/receipts/{id}/image` |
| 수정 · 확정 · 삭제 | `PUT /api/receipts/{id}`, `POST /api/receipts/{id}/confirm`, `DELETE /api/receipts/{id}` |
| 분석 | `GET /api/analysis/monthly-trend` |

<br>

## 📝 Known Issues
- 통계 화면은 영수증을 한 번에 100건까지만 불러옵니다. 100건이 넘으면 일부 데이터가 누락될 수 있습니다(전체 페이지네이션 예정).

<br>

## 👥 Team

| 이름 | 역할 |
| --- | --- |
| **강현서** (조장) | AI · Gateway · 인프라 |
| **권건우** | WinForms 시각화 |
| **남건희** | Auth |
| **선현진** | Receipt / OCR |

<br>

## 📄 License

[MIT](./LICENSE)
