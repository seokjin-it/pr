# AI 브랜딩 랜딩 페이지

AI 협업 방법을 활용하여 업무 생산성을 극대화하고 창의적인 일에 집중하는 즐거움을 제공하는 개인 브랜딩 랜딩 페이지입니다.

## 📋 프로젝트 개요

이 프로젝트는 AI 협업 전문가를 위한 모바일 퍼스트 랜딩 페이지로, 어두운 파랑색 톤의 현대적인 디자인을 특징으로 합니다.

## 🎨 주요 특징

- **모던한 디자인**: 어두운 파랑색 계열의 그라데이션 배경과 카드 기반 레이아웃
- **반응형 디자인**: 모바일, 태블릿, 데스크톱 모든 기기에 최적화
- **인터랙티브**: 스크롤 애니메이션, 3D 카드 효과, 버튼 리플 효과
- **순수 바닐라**: HTML, CSS, JavaScript만으로 구현 (프레임워크 없음)
- **성능 최적화**: Intersection Observer, requestAnimationFrame 활용

## 📁 파일 구조

```
pr/
├── index.html      # 메인 HTML 파일
├── style.css       # 스타일시트
├── script.js       # JavaScript 인터랙션
└── README.md       # 프로젝트 문서
```

## 🚀 시작하기

### 실행 방법

1. 프로젝트를 다운로드하거나 클론합니다
2. `index.html` 파일을 브라우저에서 엽니다
3. 별도의 빌드나 설치 과정이 필요 없습니다!

### 로컬 서버로 실행 (선택사항)

```bash
# Python 3 사용 시
python -m http.server 8000

# Node.js의 http-server 사용 시
npx http-server
```

## 📝 콘텐츠 구성

### 1. 히어로 섹션
- 메인 타이틀: "AI와 함께하는 생산성 혁신"
- 부제 및 소개 문구
- 패럴랙스 스크롤 효과

### 2. 주요 콘텐츠 (3개 카드)
- **AI 워크 스마트**: 반복 작업 자동화 및 생산성 향상
- **AI 동료 만들기**: 맞춤형 AI 어시스턴트 구축
- **AI로 데이터 인사이트 발견**: 데이터 분석 및 인사이트 도출

### 3. 커피챗 CTA
- 구글 폼 연동 버튼
- 리플 효과 및 호버 애니메이션

### 4. 연락처 섹션
- 이메일, LinkedIn, GitHub 링크

## 🎨 디자인 시스템

### 컬러 팔레트
- **주요 배경**: `#0a192f`, `#112240`, `#1e3a8a`
- **강조 색상**: `#60a5fa`, `#3b82f6`
- **텍스트**: `#e2e8f0`, `#cbd5e1`, `#94a3b8`

### 반응형 브레이크포인트
- 모바일: 320px ~ 768px
- 태블릿: 768px ~ 1024px
- 데스크톱: 1024px 이상

## ⚙️ 주요 기능

### CSS 기능
- CSS 변수로 테마 관리
- Flexbox & Grid 레이아웃
- 그라데이션 배경 및 블러 효과
- 호버 애니메이션 및 그림자
- `prefers-reduced-motion` 지원

### JavaScript 기능
- **Intersection Observer**: 스크롤 시 카드 페이드인
- **패럴랙스 효과**: 히어로 섹션 스크롤 애니메이션
- **3D 카드 효과**: 마우스 움직임에 반응하는 카드 틸트
- **리플 효과**: 버튼 클릭 시 물결 효과
- **부드러운 스크롤**: 앵커 링크 스크롤 애니메이션

## 🔧 커스터마이징 가이드

### 1. 커피챗 URL 변경
`script.js` 파일에서 구글 폼 URL을 수정하세요:

```javascript
const googleFormUrl = 'https://forms.gle/YOUR_FORM_ID';
```

### 2. 연락처 정보 수정
`index.html`의 연락처 섹션에서 이메일과 소셜 미디어 링크를 수정하세요:

```html
<a href="mailto:your-email@example.com" class="contact-link">
```

### 3. 콘텐츠 텍스트 수정
`index.html`에서 각 섹션의 제목과 설명을 원하는 내용으로 변경하세요.

### 4. 색상 테마 변경
`style.css`의 CSS 변수를 수정하여 색상을 커스터마이징하세요:

```css
:root {
    --bg-primary: #0a192f;
    --accent-primary: #60a5fa;
    /* ... */
}
```

### 5. 아이콘 변경
현재는 SVG 아이콘을 직접 포함하고 있습니다. [Feather Icons](https://feathericons.com/)나 다른 아이콘 라이브러리를 사용할 수 있습니다.

## 🌐 배포하기

### GitHub Pages
1. GitHub 저장소에 푸시
2. Settings > Pages > Source를 `main` 브랜치로 설정
3. 몇 분 후 `https://username.github.io/repository-name`에서 접속 가능

### Netlify
1. [Netlify](https://www.netlify.com/)에서 "New site from Git" 선택
2. 저장소 연결
3. 자동 배포 완료

### Vercel
1. [Vercel](https://vercel.com/)에서 "Import Project" 선택
2. 저장소 연결
3. 자동 배포 완료

## 📱 브라우저 호환성

- Chrome/Edge (최신 버전)
- Firefox (최신 버전)
- Safari (최신 버전)
- 모바일 브라우저 (iOS Safari, Chrome Mobile)

## 🔍 SEO 최적화

프로젝트에는 기본 메타 태그가 포함되어 있습니다. 추가 최적화를 위해:

1. **Open Graph 이미지 추가**:
```html
<meta property="og:image" content="https://your-domain.com/og-image.jpg">
```

2. **파비콘 추가**:
```html
<link rel="icon" type="image/png" href="favicon.png">
```

3. **구조화된 데이터** (JSON-LD) 추가 고려

## 📈 성능 최적화 팁

- 이미지 추가 시 WebP 포맷 사용
- CSS/JS 파일 압축 (배포 시)
- CDN 사용 고려
- Lighthouse 점수 확인 및 개선

## 🤝 기여하기

개선 사항이나 버그를 발견하시면 이슈를 등록하거나 PR을 보내주세요!

## 📄 라이선스

이 프로젝트는 개인 사용 목적으로 자유롭게 사용 가능합니다.

## 📞 문의

프로젝트에 대한 문의는 커피챗을 통해 신청해주세요!

---

**Made with ❤️ using HTML, CSS, and JavaScript**
