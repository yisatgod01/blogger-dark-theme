# Blogger Essential Dark Theme

Google Blogger 기본 **Essential (Contempo)** 테마를 깔끔한 **정중앙 1컬럼 레이아웃 + 다크/라이트 모드 토글** 형태로 개선한 공개 배포용 범용 테마입니다.

<img width="1582" height="928" alt="image" src="https://github.com/user-attachments/assets/b8d3084b-6977-4e5e-9baa-4d2a385d368f" />
<img width="1001" height="935" alt="image" src="https://github.com/user-attachments/assets/9ddb91f2-5af7-4efd-9901-f1563548409e" />


## 다운로드 (v1.0.0)

- **직접 다운로드 (v1.0.0)**: [blogger-essential-dark-theme.xml](https://github.com/yisatgod01/blogger-dark-theme/releases/download/v1.0.0/blogger-essential-dark-theme.xml)
- **최신 릴리즈 직접 다운로드**: [blogger-essential-dark-theme.xml (latest)](https://github.com/yisatgod01/blogger-dark-theme/releases/latest/download/blogger-essential-dark-theme.xml)
- **Releases 페이지**: [GitHub Releases](https://github.com/yisatgod01/blogger-dark-theme/releases)

---

## 주요 특징

1. **좌측 빈 사이드바 제거 및 정중앙 정렬**
   - Essential(Contempo) 테마의 좌측 사이드바와 햄버거 메뉴 여백을 제거하고 본문을 최대 `900px` 폭으로 화면 정중앙에 배치합니다.
   - 데스크톱·태블릿·모바일 반응형 여백과 카드 라운드 처리를 지원합니다.
2. **상단 헤더 다크/라이트 모드 토글 버튼**
   - 우측 상단 검색 아이콘(`🔍`) 왼쪽에 `다크` / `라이트` 전환 버튼을 자동 배치합니다.
   - 검색창이 열리면 토글 버튼이 자연스럽게 숨겨져 검색바 폭을 확보하며, `560px` 이하 모바일 화면에서는 아이콘 전용 버튼으로 축소됩니다.
3. **깜빡임(FOUC) 방지 및 시스템 테마 연동**
   - `</head>` 직전 초기화 스크립트가 `localStorage` 저장값 또는 OS 다크모드(`prefers-color-scheme: dark`)를 즉시 반영해 첫 화면 깜빡임을 방지합니다.
4. **테마 외곽 + 본문 인라인 스타일 다크모드 대응**
   - 헤더, 검색창, 포스트 카드, 공유 메뉴, 라벨, 댓글, 푸터는 물론 인라인 스타일(`#ffffff`, `#f1f8ff`, `#202124`, `#3c4043`, `#1a73e8` 등)이 포함된 기존 게시글까지 다크모드로 자동 변환합니다.

---

## 파일 구성

```text
.
├── blogger-essential-dark-theme.xml       # Blogger 테마 복원(업로드)용 완성 XML
├── src/
│   ├── blogger-essential-dark-theme.css   # 커스텀 CSS (]]></b:skin> 바로 위 삽입용)
│   ├── darkmode-head.html                 # FOUC 방지 초기화 스크립트 (</head> 바로 위 삽입용)
│   └── darkmode-toggle.html               # 토글 버튼 마운트 스크립트 (</body> 바로 위 삽입용)
├── README.md
└── LICENSE
```

---

## 적용 방법

> **적용 전 백업 권장**  
> [Blogger 관리자](https://www.blogger.com/) → **테마** → `맞춤설정` 옆 `▼` 화살표 → **백업**으로 현재 테마 XML을 먼저 보관해 두세요.

### 방법 1. 완성 XML 파일로 원클릭 복원 (가장 간편)

1. [blogger-essential-dark-theme.xml](https://github.com/yisatgod01/blogger-dark-theme/releases/download/v1.0.0/blogger-essential-dark-theme.xml)을 다운로드합니다.
2. Blogger 관리자 → **테마** → `맞춤설정` 옆 `▼` 화살표 → **복원** → **업로드**를 선택해 다운로드한 XML 파일을 업로드합니다.
3. 적용 후 **레이아웃**에서 필요 시 기존 위젯/AdSense 설정을 확인합니다.

### 방법 2. 기존 테마 HTML에 수동 붙여넣기 (기존 위젯·AdSense 100% 보존)

이미 Blogger Essential(Contempo) 테마를 사용 중이고 기존 위젯·AdSense ID·설정을 그대로 유지하고 싶다면 `src/` 파일 3개만 HTML 편집기에 붙여넣으면 됩니다.

1. Blogger 관리자 → **테마** → `맞춤설정` 옆 `▼` 화살표 → **HTML 편집**을 엽니다.
2. **CSS 추가**
   - 편집기에서 `Ctrl+F` (Mac: `Cmd+F`)로 `]]></b:skin>`을 검색합니다.
   - `]]></b:skin>` **바로 위**에 [`src/blogger-essential-dark-theme.css`](./src/blogger-essential-dark-theme.css) 전체 내용을 붙여넣습니다.
3. **깜빡임(FOUC) 방지 초기화 스크립트 추가**
   - `</head>`를 검색해 **바로 위**에 [`src/darkmode-head.html`](./src/darkmode-head.html) 전체 내용을 붙여넣습니다.
4. **다크모드 토글 버튼 스크립트 추가**
   - 맨 아래 `</body>`를 검색해 **바로 위**에 [`src/darkmode-toggle.html`](./src/darkmode-toggle.html) 전체 내용을 붙여넣습니다.
5. 우측 상단 **저장** 버튼을 클릭합니다.

---

## 적용 후 확인 체크리스트

- [ ] 넓은 PC 화면(1600px 이상)에서 좌측 흰색 사이드바가 사라지고 본문이 정중앙에 배치되는지 확인
- [ ] 상단 헤더 검색 아이콘 왼쪽에 `다크` / `라이트` 전환 버튼이 표시되는지 확인
- [ ] 다크모드 전환 후 새로고침(F5)해도 선택한 테마가 깜빡임 없이 유지되는지 확인
- [ ] 검색 아이콘 클릭 시 토글 버튼이 숨겨지고 검색창이 정상 펼쳐지는지 확인
- [ ] 모바일 화면에서도 블로그 제목·토글 버튼·검색 아이콘이 겹치지 않는지 확인

---

## 라이선스

[MIT License](./LICENSE)
