# SYKA 디자인 명세서

> 디자인 도구: [SuperDesign](https://app.superdesign.dev/) 활용 권장

---

## 1. 비주얼 컨셉

**테마:** 한인의 자부심 × 미래지향적 모던함
**무드:** Bold, Trustworthy, Dynamic — 비영리지만 스타트업처럼 보이는 느낌

---

## 2. 컬러 팔레트

| 역할 | 색상 | 코드 |
|------|------|------|
| Primary | 딥 네이비 | `#0A1628` |
| Accent | 골드 | `#C9A84C` |
| Background | 오프화이트 | `#F8F7F4` |
| Text | 차콜 | `#1C1C1E` |
| Highlight | 한국 레드 (포인트) | `#C0392B` |
| Dark Mode BG | 딥 블랙 | `#0D0D0D` |

---

## 3. 타이포그래피

| 용도 | 폰트 | 비고 |
|------|------|------|
| 헤드라인 | Playfair Display | 권위감, 신뢰 |
| 본문 | Inter | 가독성 |
| 한국어 | Noto Sans KR | 한/영 혼용 지원 |
| 강조 숫자 | DM Serif Display | 임팩트 카운터용 |

---

## 4. 페이지 구조 & 화면 흐름

### 메인 페이지 섹션 순서
1. **Hero** — 풀스크린 + 임팩트 키워드 타이핑 애니메이션
2. **임팩트 카운터** — 숫자가 올라가는 애니메이션 (회원 수, 이벤트 수, 후원 금액)
3. **SYKA 스토리** — 인터랙티브 연도별 타임라인 (창립~현재~2026)
4. **핵심 프로그램** — 3D 호버 카드 (이벤트 / 멘토십 / 커뮤니티)
5. **도너 & 투자자 섹션** — 투명성 강조 + CTA
6. **2026 포럼 등록** — 메인 CTA 섹션
7. **커뮤니티** — 멤버 사진 그리드 + 지도
8. **Footer** — 뉴스레터 + SNS + 그랜트 정보

---

## 5. 트렌디한 인터랙티브 요소

### 필수 구현 (SuperDesign에서 시작)
- **Scroll-triggered animations** — 섹션 진입 시 fade-up / slide-in
- **Impact Counter** — 숫자가 0부터 실제값까지 올라가는 효과
- **Parallax Hero** — 배경 이미지와 텍스트의 스크롤 속도 차이
- **Interactive Timeline** — 연도 클릭 시 해당 연도 하이라이트

### 추가 구현
- **3D Tilt Card** — 마우스 움직임에 반응하는 카드 효과
- **Glassmorphism** — 도너 포털 카드 디자인
- **Smooth Page Transitions** — 페이지 전환 시 슬라이드 효과
- **Dark Mode Toggle** — 헤더에 토글 스위치
- **Magnetic Buttons** — CTA 버튼이 마우스를 따라오는 효과
- **Lottie Animations** — 로딩 화면 + 빈 상태 일러스트

---

## 6. 주요 컴포넌트

### Hero 섹션
```
배경: 풀스크린 딥 네이비 + 골드 파티클 효과
헤드라인: "한인의 다음 세대를 / 이끄는 사람들"
서브: "Society of Young Korean Americans"
CTA: [2026 포럼 등록하기] [더 알아보기]
```

### 임팩트 카운터
```
[ 1,200+ ]    [ 50+ ]      [ $2M+ ]
  Active        Events       Grants
  Members       Hosted       Secured
```

### 도너 포털 카드 (Glassmorphism)
```
┌─────────────────────────────┐
│  🏆 Impact Report 2024      │
│  투명한 재정 공개            │
│  [리포트 다운로드] [기부하기] │
└─────────────────────────────┘
```

---

## 7. 반응형 브레이크포인트

| 기기 | 너비 |
|------|------|
| 모바일 | 375px |
| 태블릿 | 768px |
| 데스크탑 | 1280px |
| 와이드 | 1920px |

---

## 8. 기술 스택 추천

| 항목 | 추천 |
|------|------|
| 프레임워크 | Next.js 14 (App Router) |
| 스타일 | Tailwind CSS |
| 애니메이션 | Framer Motion + GSAP |
| 3D 효과 | Three.js (파티클) |
| 아이콘 | Lucide React |
| 폰트 | Google Fonts |
| 배포 | Vercel |

---

## 9. SuperDesign 활용 가이드

1. [app.superdesign.dev](https://app.superdesign.dev/) 접속
2. 위 컬러 팔레트와 컨셉을 입력
3. Hero 섹션 / 도너 포털 / 이벤트 카드 순으로 생성
4. 생성된 컴포넌트를 Next.js + Tailwind에 이식

---

*SYKA Design Spec v1.0 — 워크숍 PART 4 디자인 팀 작업*
