## 목차
- [브랜치 및 Git 관련 컨벤션](#브랜치-및-git-관련-컨벤션)
- [폴더 구조](#폴더-구조)
- [코드 스타일](#코드-스타일)
- [CSS 스타일링](#css-스타일링)
- [TypeScript 타입 정의](#typescript-타입-정의)
- [컴포넌트 작성 규칙](#컴포넌트-작성-규칙)

## 패키지 매니저
- **pnpm**

## 브랜치 및 Git 관련 컨벤션

### 브랜치명 컨벤션
브랜치명에는 항상 이슈 번호를 포함합니다.

```
{브랜치타입}/{이슈번호}-{기능명}
```

예: `feature/123-login`

#### 브랜치 타입
- **기능 개발 (Feature)**: `feature/기능명-이슈번호` (예: feature/login-123)
- **디자인 (Design)**: `design/기능명-이슈번호` (예: design/menu-33)
- **버그 수정 (Bugfix)**: `bugfix/버그명-이슈번호` (예: bugfix/typo-456)
- **핫픽스 (Hotfix)**: `hotfix/문제명-버전` (예: hotfix/security-1.2.3)
- **릴리스 (Release)**: `release/버전` (예: release/1.3.0)
- **문서 작업 (Documentation)**: `docs/문서명` (예: docs/readme-update)
- **리팩토링 (Refactoring)**: `refactor/컴포넌트-이슈번호` (예: refactor/navigation-789)
- **실험 (Experiment)**: `experiment/실험명` (예: experiment/new-algorithm)
- **테스트 (Test)**: `test/테스트명-이슈번호` (예: test/unit-tests-111)
- **설정 (Configuration)**: `config/설정명` (예: config/ci-cd)
- **스타일 (Style)**: `style/스타일명-이슈번호` (예: style/css-cleanup-222)
- **디펜던시 업데이트 (Dependency Update)**: `deps/업데이트명` (예: deps/upgrade-react)

### 커밋 컨벤션
커밋 메시지에 이슈 번호를 포함합니다.

```
{깃모지}: {커밋 메시지} #{이슈번호}
```

예: `✨: 로그인 기능 구현 #123`

#### Gitmoji 사용
| 이모지 | 코드 | 의미 |
|-------|------|------|
| ✨ | `:sparkles:` | 새로운 기능 추가 |
| 🐛 | `:bug:` | 버그 수정 |
| 🔥 | `:fire:` | 불필요한 코드 삭제 |
| 🚀 | `:rocket:` | 배포 |
| 🎨 | `:art:` | 코드 스타일 개선 |
| 🔧 | `:wrench:` | 설정 파일 변경 |
| ♻️ | `:recycle:` | 리팩토링 |
| 📝 | `:memo:` | 문서 수정 |
| 🚑 | `:ambulance:` | 긴급 수정 (hotfix) |
| ✅ | `:white_check_mark:` | 테스트 코드 추가 |

### PR(Pull Request) 연결
PR 설명에 키워드와 이슈 번호를 포함합니다.

```
Closes #{이슈번호}
```

예: `Closes #123`

## 폴더 구조

```
└── src
    ├── app
    │   ├── (auth)/ # 로그인/회원가입등 관련된 라우트그룹
    │   ├── (goal)/ # 목표설정에 필요한 라우트 그룹
    │   ├── (mypage)/ # 마이페이지 관련 라우트 그룹
    │   ├── api/ #API 라우트
    │   ├── error.tsx # 전역 에러페이지
    │   ├── favicon.ico
    │   ├── layout.tsx
    │   ├── loading.tsx # 전역 로딩페이지
    │   └── page.tsx # 홈페이지
    ├── assets
    │   ├── logo - # logo 이미지
    │   ├── icons 
    │   │       ├── common - # 공통 아이콘
    │   │       └── (...) - # 페이지별, 기능별 아이콘 
    │   ├── character - # 캐릭터 이미지들
    │   └── (...) -  # 페이지별 이미지들
    ├── components
    │   ├── common - # 공통 컴포넌트
    │   │   └── button
    │   │       ├── button.module.scss
    │   │       ├── button.stories.tsx
    │   │       └── index.tsx
    │   ├── features/  # 특정 기능 관련 컴포넌트
    │   └── layout/ # 레이아웃관련 컴포넌트
    ├── hooks # 커스텀 훅
    ├── lib
    │   ├──constants/
    │   └── utils/
    ├── queries
    ├── stores
    ├── stories
    ├── styles # 전역 스타일
    └──types # 타입 정의
```

## 코드 스타일

### import 순서
eslint 설정에 맞추어 다음 순서로 정렬합니다:
1. React 관련 라이브러리
2. 서드파티 패키지
3. 내부 컴포넌트
4. 타입 정의 (TypeScript)
5. 스타일 관련
6. 에셋 (이미지 등)

### 네이밍 컨벤션

| 컨벤션 | 사용 위치 | 예시 |
|-------|----------|------|
| 카멜 케이스 | 변수, 함수, 객체속성 | `userName`, `getUserInfo()` |
| 파스칼 케이스 | 클래스, 컴포넌트, 타입 | `UserProfile`, `OrderManager` |
| 스네이크 케이스 | 데이터베이스, 환경변수 | `user_id`, `API_KEY` |
| 케밥 케이스 | URL, CSS 클래스, 폴더명, 파일명 | `.button-primary`, `user-profile.js` |

### export 및 함수 선언

함수 선언 (카멜 케이스):
```tsx
export const handleClick = () => {
    // 함수내용
}
```

컴포넌트 선언 (파스칼 케이스):
```tsx
const Component = () => {
    // 컴포넌트 내용
}
export default Component;
```

### 컴포넌트 내 함수명 관련(handleClick, onClick)
- `handleClick`은 주로 컴포넌트 내부에서 정의하는 함수 이름으로 사용
- `onClick`은 JSX 요소에 이벤트를 연결하거나 props로 전달할 때 사용

```tsx
function MyComponent() {
  const handleClick = () => {
    console.log('버튼이 클릭됨');
  };
  
  return <button onClick={handleClick}>클릭</button>;
}
```

## CSS 스타일링

### 단위 사용
- rem 단위로 통일 
global 스타일 파일에서 `font-size: 62.5%;`  로 적용합니다. (1rem = 10px = 62.5%)

### CSS 클래스명 규칙
- **BEM(Block Element Modifier)** 방식 사용
  
  예: `.block__element--modifier`

## TypeScript 타입 정의

### Interface vs Type 사용 규칙
- **interface**: 컴포넌트 props, API 응답 등 확장 가능성이 있는 객체 구조
- **type**: 유니온 타입, 튜플, 함수 타입 등 단순한 타입 정의

```tsx
/* Interface 사용 */
// API 응답 타입 (확장성을 고려)
interface BaseResponse extends AxiosResponse {
  success: boolean;
  error: {
    message: string;
    status: number;
    errorCode: string;
  };
}

export interface LoginResponse extends BaseResponse {
  response: {
    accessToken: string;
    refreshToken: string;
    isSignUp: boolean;
  };
}

// 컴포넌트 Props (확장성을 고려)
interface ButtonProps {
  variant: 'primary' | 'secondary';
  onClick?: () => void;
}

// 확장이 필요한 객체 구조
interface BaseConfig {
  theme: string;
}

interface AdvancedConfig extends BaseConfig {
  features: string[];
}

/* Type 사용 */
type Status = "pending" | "success" | "error";

type Point = [number, number];

type Callback = (data: string) => void;

type ApiResponse<T> = { data: T; error?: string };
```

## 컴포넌트 작성 규칙

### 컴포넌트 내 순서(훅, 함수)

1. **Props 구조분해할당 및 기본값 설정**
   - 컴포넌트에 전달된 props를 분해하고 필요한 기본값 설정
2. **useState 훅**
   - 상태 관련 훅을 그룹화하여 배치
   - 관련 상태들은 함께 배치
3. **useRef 훅**
   - DOM 요소 참조 또는 값을 저장하는 useRef 훅 배치
4. **useContext 훅**
   - Context에서 값을 가져오는 useContext 훅 배치
5. **useMemo와 같은 계산 관련 훅**
   - 계산된 값을 메모이제이션하는 useMemo 훅 배치
6. **useCallback으로 메모이제이션된 이벤트 핸들러**
   - 성능 최적화를 위해 useCallback으로 감싼 함수들 배치
7. **useEffect 훅 (부수 효과)**
   - 사이드 이펙트 처리를 위한 useEffect 훅 배치
   - 관련 로직끼리 그룹화하여 배치
8. **일반 핸들러 함수**
   - useCallback으로 감싸지 않은 일반 이벤트 핸들러 함수 배치
9. **기타 헬퍼 함수**
   - 데이터 변환, 유틸리티 기능을 수행하는 헬퍼 함수 배치
10. **조건부 렌더링을 위한 함수**
    - JSX 반환하는 조건부 렌더링 함수 배치
11. **최종 반환 (JSX)**
    - 컴포넌트의 최종 JSX 구조 반환

```tsx
function MyComponent(props) {
  // 1. Props 구조분해할당 및 기본값 설정
  const { propA, propB = defaultValue } = props;
  
  // 2. useState 훅
  const [state1, setState1] = useState(initialState1);
  const [state2, setState2] = useState(initialState2);
  
  // 3. useRef 훅
  const ref1 = useRef(null);
  const ref2 = useRef(null);
  
  // 4. useContext 훅
  const contextValue = useContext(MyContext);
  
  // 5. useMemo와 같은 계산 관련 훅
  const computedValue = useMemo(() => {
    return expensiveComputation(state1, state2);
  }, [state1, state2]);
  
  // 6. useCallback으로 메모이제이션된 이벤트 핸들러
  const handleSomething = useCallback(() => {
    // 이벤트 처리 로직
  }, [relevantDependencies]);
  
  // 7. useEffect 훅 (부수 효과)
  useEffect(() => {
    // 컴포넌트 마운트 시 실행할 코드
    return () => {
      // 클린업 코드
    };
  }, [dependencies]);
  
  // 8. 일반 핸들러 함수 (useCallback으로 감싸지 않은)
  const handleClick = () => {
    setState1(newValue);
  };
  
  // 9. 기타 헬퍼 함수
  function formatData(data) {
    return data.map(item => ({...}));
  }
  
  // 10. 조건부 렌더링을 위한 함수
  const renderConditionalContent = () => {
    if (condition) {
      return <SomeComponent />;
    }
    return <OtherComponent />;
  };
  
  // 11. 최종 반환 (JSX)
  return (
    <div>
      {/* 컴포넌트 렌더링 */}
    </div>
  );
}
```