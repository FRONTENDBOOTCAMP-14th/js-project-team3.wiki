# Coding & Git Convention Guide  
> **프로젝트 일관성과 협업 효율성을 높이기 위한 가이드입니다.**  
> 코드 스타일, 네이밍, Git 전략 등 팀 전체가 같은 기준을 따르도록 설정한 원칙입니다.

---

## 📌 HTML/CSS 네이밍 규칙

- `id` → **camelCase**  
  예: `userCard`, `scrollTarget`

-  `class` → **kebab-case + BEM 방식**   
  예: `user-card → block`  
`user-card__image → block의 하위 element`  
`user-card--active → block의 상태 modifier`


- **파일명, 폴더명, 이미지명** → kebab-case  
  예: `user-profile.js`, `img-folder/`

✅ `id`보다는 `class` 사용을 권장합니다.  
✅ `id`는 고유성으로 인해 스타일 재사용 및 유지보수에 불리합니다.

---

## 📌 스타일링 원칙

- **색상, 폰트, 크기 등은 변수로 관리**  
  → CSS 변수 또는 SCSS 변수 사용  
  
css
  :root {
    --main-color: #1e90ff;
    --font-heading: 'Pretendard', sans-serif;
  }
  
- **아이콘/일러스트는 `.svg` + `<img>` 태그 활용**  
  → icon 파일은 .svg 확장자, image 파일은 .png 확장자 사용
  → 브라우저 최적화 및 동적 스타일링에 유리

- **반응형 이미지 처리**  
  - `picture` 태그 대신 `background-image` 속성을 선호  
  - 이유: CSS/JS에서 제어 및 리팩토링이 쉬움

---

## 📌 JavaScript 네이밍 규칙

- **변수명, 함수명** → **camelCase**  
  예: `currentPage`, `getTimeAgo()`, `loadAndRenderMatches()`

- **상수명** → **UPPER_SNAKE_CASE**  
  예: `RESULT_KEY_VALUE`, `MATCHES_PER_PAGE`, `API_BASE_URL`

- **클래스명** → **PascalCase**  
  예: `ApiService`

- **파일명** → **kebab-case**  
  예: `score-detail.js`, `api-proxy.js`

---

## 📌 코드 구조 및 스타일

### 함수 및 변수 선언 순서
```javascript
// 1. 상수 선언
const RESULT_KEY_VALUE = { "1": "승리", "2": "패배" };
const MATCHES_PER_PAGE = 5;

// 2. 전역 변수 선언
let currentPage = 1;
let allMatches = [];

// 3. 헬퍼 함수들
function getTimeAgo(dateMatchString) { ... }

// 4. 메인 함수들
async function loadAndRenderMatches() { ... }

// 5. 이벤트 핸들러들
async function handleDetailToggle(e) { ... }

// 6. export 함수들
export async function renderScoreDetail() { ... }
```

### 주석 스타일
```javascript
// --- 섹션 구분선 ---
// --- 상수 및 상태 변수 ---
// --- 순수 헬퍼 함수 ---
// --- HTML 생성 함수 ---
// --- 이벤트 핸들러 ---
// --- 메인 컴포넌트 함수 ---
```

---

## 📌 ES6+ 문법 사용 규칙

- **화살표 함수** → 간단한 함수나 콜백에서 사용  
  예: `const icons = { ... }`

- **구조 분해 할당** → 객체/배열에서 값 추출 시 사용  
  예: `const { kill = 0, death = 0, assist = 0 } = matchData;`

- **템플릿 리터럴** → 문자열 연결 시 사용  
  예: `return \`${year}.${month}.${day}.\`;`

- **async/await** → 비동기 처리 시 사용  
  예: `async function loadMatchDetail() { ... }`

---

## 📌 에러 처리 및 로깅

### 콘솔 로그 규칙
```javascript
// 일반 로그
console.log(`[API] 요청 URL: ${url}`);

// 경고 로그
console.warn(`[API] ⚠️  개발 환경에서 API 키가 설정되지 않았습니다.`);

// 에러 로그
console.error(`[API] ${endpoint} 요청 실패:`, error.message);
```

### 에러 처리 패턴
```javascript
try {
  const result = await apiService.getMatchDetail(matchId);
  // 성공 처리
} catch (error) {
  console.error(`Error fetching match detail:`, error);
  // 에러 처리
}
```

---

## 📌 모듈 시스템

### Import/Export 규칙
```javascript
// CSS 파일 import
import "./score-detail.css";

// 모듈 import
import { apiService } from "../../services/api.js";

// 함수 export
export async function renderScoreDetail(targetElement, props = {}) { ... }
```

### 파일 구조 규칙
- 각 컴포넌트는 독립적인 폴더로 구성
- CSS, HTML, JS 파일을 같은 폴더에 배치
- 유틸리티 함수는 `utils/` 폴더에 분리

---

## 📌 ESLint 규칙

### 활성화된 규칙
- `no-unused-vars`: 사용하지 않는 변수 경고
- `no-console`: console 사용 허용
- `no-undef`: 정의되지 않은 변수 경고
- `prefer-const`: 가능한 경우 const 사용 권장
- `no-var`: var 사용 금지

### 비활성화된 규칙
- `no-unused-vars`: "off" (개발 중 임시 변수 허용)
- `no-console`: "off" (디버깅용 로그 허용)

---

## 📌 추가 가이드라인

- **함수 길이**: 한 함수는 50줄 이내로 유지
- **변수 스코프**: 가능한 한 지역 변수 사용
- **매직 넘버**: 상수로 분리하여 의미 명확화
- **비동기 처리**: Promise.allSettled() 사용으로 안정성 확보
- **타입 체크**: typeof, instanceof 등으로 타입 검증

---

## 📌 Git 커밋 메시지 컨벤션

| 타입        | 설명                      |
|-------------|---------------------------|
| feat        | 새로운 기능 추가           |
| fix      | 버그 수정                  |
| docs        | 문서 수정                  |
| modify      | 기능 변경을 포함한 코드 수정 |
| refactor    | 리팩토링 (동작 변화 없음)   |
| design      | CSS 등 UI 관련 변경         |
| comment     | 주석 추가 및 수정           |
| style       | 코드 포맷, 공백, 세미콜론 등 포맷팅 |
| test        | 테스트 코드 관련 작업       |
| chore       | 빌드, 패키지 설정 등 운영 코드 작업 |
| init        | 초기 프로젝트 세팅          |
| rename      | 파일 또는 폴더명 변경       |
| remove      | 파일 삭제                  |
| merge       | 브랜치 병합 시 사용         |
| build       | 라이브러리, 패키지 설치      |
| accessibility | 접근성 관련 코드 작업     |

✅ **형식 예시:**  
` feat : 로그인 기능 구현`  
` refactor : 카드 컴포넌트 구조 개선`

---

## 📌 Git 브랜치 전략

GitHub Flow branch 전략 사용

- `main`  
  → 실제 배포에 사용되는 **최종 브랜치**

- `feature/기능명`  
  → 단위 작업 브랜치  
  예: `feature/signup-form` - 기능추가 브랜치  
`fix/signup-form` - 버그 수정 브랜치  
`refactor/signup-form` - 리팩토리 작업 브랜치  
`docs/signup-form` - 문서작업 브랜치  
`chore/signup-form` - 개발 환경 설정 변경 브랜치

---

## 📌 추가 가이드라인

- **접근성**: 시맨틱 태그 + WAI-ARIA 속성 적극 사용
- **주석 작성**: 복잡하거나 비직관적인 로직에는 주석 필수
- **파일 구조**: 기능 단위로 폴더 구조를 설계해 유지보수성 확보
- **코드 리뷰**: 모든 PR은 최소 1명 이상의 리뷰 후 머지