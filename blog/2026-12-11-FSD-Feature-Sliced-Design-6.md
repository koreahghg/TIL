---
title: "FSD (Feature-Sliced Design)"
date: 2026-12-11
tags: []
tistory_url: https://koreahghg.tistory.com/6
---

## **시작하며**

react로 프로젝트를 진행하다 보면 컴포넌트나 기능이 많아지면서 폴더 구조를 어떻게 관리해야 할지 고민하게 됩니다.

처음에는 components, hooks, utils처럼 파일의 종류에 따라 폴더를 나누는 방식으로 코드를 관리했는데요.

프로젝트 규모가 커질수록 관련된 코드가 여러 폴더에 흩어지고

특정 기능을 수정할 때 여러 파일을 찾아다녀야 하는 경우도 있었습니다.

이런 문제를 해결하기 위한 아키텍처 중 하나가 바로 FSD(Feature-Sliced Design)입니다

이번 글에서는 FSD가 무엇인지부터 기본적인 폴더 구조와 주요 규칙

실제 프로젝트에 적용하는 방법까지 공부하면서 알게 된 내용을 정리해보려고 합니다.

---

## **FSD란?**

### FSD란?

FSD(Feature-Sliced Design)는 프론트엔드 프로젝트의 코드를 체계적으로 구성하기 위한 아키텍처 방법론입니다.

단순히 파일을 종류별로 나누는 것이 아니라 애플리케이션의 역할과 기능을 기준으로 코드를 분리하는 방식입니다.

프로젝트가 커지면 여러 기능이 서로 연결되고 코드 간 의존성도 복잡해질 수 있습니다.

FSD는 이러한 문제를 줄이고 각 기능의 역할과 책임을 명확하게 구분할 수 있도록 도와줍니다.

특히 Layer, Slice, Segment라는 세 가지 구조를 이용해 프로젝트를 구성한다는 특징이 있습니다.

### 왜 사용하는 걸까?

일반적으로 React 프로젝트를 처음 만들면 다음과 같이 폴더를 구성하기도 합니다.

```
src/
├── components/
├── hooks/
├── pages/
├── utils/
└── api/
```

처음에는 간단하고 이해하기 쉽지만 프로젝트가 커지면 여러 기능과 관련된 코드가 각각 다른 폴더에 분산될 수 있습니다.

예를 들어 로그인 기능을 수정하려고 해도 로그인 컴포넌트, API 요청 함수, 상태 관리 코드가 서로 다른 위치에 있다면 관련 코드를 찾는 데 시간이 걸릴 수 있습니다.

FSD에서는 기능이나 도메인을 기준으로 코드를 구성하기 때문에 관련된 코드를 한곳에서 관리하기 쉬워집니다.

---

## **FSD의 기본 구조**

FSD는 크게 Layer, Slice, Segment 세 가지 단계로 구성됩니다.

### Layer

Layer는 FSD의 가장 상위 단계로, 코드의 책임과 역할에 따라 프로젝트를 나누는 기준입니다.

기본적으로 다음과 같은 계층으로 구성됩니다.

```
src/
├── app/
├── pages/
├── widgets/
├── features/
├── entities/
└── shared/
```

FSD 공식 문서에서는 총 7개의 Layer를 정의하고 있으며, 그중 processes는 현재 Deprecated 상태입니다.

각 Layer의 역할은 다음과 같습니다.

**1\. App**

애플리케이션 전체에 필요한 설정과 초기화 코드를 관리합니다.

예를 들어 전역 스타일, 라우팅 설정, Provider 등이 들어갈 수 있습니다.

**2\. Pages**

사용자에게 보여지는 페이지 단위를 관리합니다.

예를 들어 로그인 페이지, 메인 페이지, 마이페이지 등이 해당합니다.

**3\. Widgets**

페이지를 구성하는 독립적인 UI 영역을 관리합니다.

예를 들어 Header, Sidebar, 게시글 목록처럼 여러 요소가 조합된 UI가 해당합니다.

**4\. Features**

사용자에게 특정한 기능이나 행동을 제공하는 코드를 관리합니다.

예를 들어 로그인, 회원가입, 게시글 작성, 좋아요 기능 등이 해당합니다.

**5\. Entities**

프로젝트에서 사용하는 핵심 데이터나 도메인을 관리합니다.

예를 들어 User, Product, Post와 같은 데이터가 해당합니다.

**6\. Shared**

프로젝트 전반에서 공통으로 사용하는 코드를 관리합니다.

예를 들어 공통 Button, Input, API 설정, 유틸리티 함수 등이 해당합니다.

![](images/2026-12-11-FSD-Feature-Sliced-Design-6/1.png)

모든 Layer를 반드시 사용해야 하는 것은 아닙니다.

프로젝트의 규모나 필요에 따라 적절한 Layer만 선택해서 사용할 수 있습니다.

### Slice

Slice는 Layer 내부에서 비즈니스 도메인이나 기능을 기준으로 코드를 나누는 단계입니다.

예를 들어 features Layer 안에서는 다음과 같이 구성할 수 있습니다.

```
features/
├── auth/
├── search/
└── create-post/
```

각각 인증, 검색, 게시글 작성이라는 기능을 기준으로 나눈 것입니다.

Layer와 달리 Slice의 이름은 정해져 있지 않으며 프로젝트의 기능과 도메인에 맞게 자유롭게 지정할 수 있습니다.

### Segment

Segment는 Slice 내부에서 코드를 기술적인 역할에 따라 나누는 단계입니다.

대표적으로 다음과 같은 Segment를 사용합니다.

-   ui: 화면을 구성하는 컴포넌트와 스타일
-   api: 서버와 통신하는 요청 함수
-   model: 데이터, 상태, 비즈니스 로직
-   lib: 해당 Slice 내부에서 사용하는 라이브러리 코드
-   config: 설정과 관련된 코드

예를 들어 로그인 기능을 다음과 같이 구성할 수 있습니다.

```
features/
└── auth/
    ├── ui/
    │   └── LoginForm.tsx
    ├── api/
    │   └── login.ts
    └── model/
        └── useLogin.ts
```

이처럼 Layer는 역할, Slice는 기능이나 도메인, Segment는 기술적인 목적을 기준으로 코드를 구분합니다

---

## **FSD의 주요 규칙**

FSD는 단순히 폴더 구조를 나누는 것뿐만 아니라 코드 간 의존성을 관리하기 위한 규칙도 가지고 있습니다.

### Layer 간 의존성 규칙

FSD에서는 상위 Layer가 하위 Layer를 참조할 수 있지만, 하위 Layer가 상위 Layer를 참조할 수는 없습니다.

기본적인 의존성 방향은 다음과 같습니다.

```
app
 ↓
pages
 ↓
widgets
 ↓
features
 ↓
entities
 ↓
shared
```

예를 들어 features에서는 entities나 shared를 사용할 수 있지만, 반대로 entities에서 features를 참조하는 것은 허용되지 않습니다.

또한 같은 Layer에 있는 다른 Slice를 직접 참조하는 것도 제한됩니다.

이러한 규칙을 통해 코드가 서로 복잡하게 연결되는 것을 방지하고 각 기능을 독립적으로 관리할 수 있습니다

### Public API

FSD에서는 다른 Slice에서 내부 파일을 직접 참조하지 않고 Public API를 통해 접근하는 것을 권장합니다.

보통 index.ts 파일을 사용해 외부에 공개할 기능을 지정합니다.

예를 들어 다음과 같이 구성할 수 있습니다.

```
features/
└── auth/
    ├── ui/
    │   └── LoginForm.tsx
    ├── model/
    │   └── useLogin.ts
    └── index.ts
```

index.ts에서는 외부에서 사용할 기능만 내보냅니다.

```
export { LoginForm } from './ui/LoginForm'
export { useLogin } from './model/useLogin'
```

이후 다른 파일에서는 다음과 같이 사용할 수 있습니다.

```
import { LoginForm } from '@/features/auth'
```

이렇게 하면 외부에서는 Slice 내부의 구체적인 폴더 구조를 알 필요 없이 공개된 기능만 사용할 수 있습니다

---

## **실제 프로젝트에 적용하기**

FSD를 이해하는 가장 좋은 방법은 기존 프로젝트의 구조를 직접 나누어 보는 것이라고 생각했습니다.

기존에는 컴포넌트나 API 요청 함수처럼 파일의 종류를 기준으로 폴더를 구성했다면 FSD에서는 각 코드가 어떤 기능과 역할을 담당하는지 먼저 생각해야 합니다.

예를 들어 게시글 관련 기능이 있는 프로젝트라면 다음과 같이 구성할 수 있습니다.

```
src/
├── app/
│   ├── providers/
│   └── styles/
│
├── pages/
│   └── post-list/
│       └── ui/
│
├── widgets/
│   └── post-list/
│       └── ui/
│
├── features/
│   ├── create-post/
│   │   ├── ui/
│   │   └── api/
│   └── like-post/
│       ├── ui/
│       └── model/
│
├── entities/
│   └── post/
│       ├── ui/
│       └── model/
│
└── shared/
    ├── ui/
    ├── api/
    └── lib/
```

여기서 게시글 자체에 대한 데이터와 UI는 entities/post에 두고 게시글 작성이나 좋아요처럼 사용자의 행동과 관련된 기능은 features에 배치할 수 있습니다.

페이지 전체는 pages, 여러 UI와 기능을 조합한 영역은 widgets에서 관리할 수 있습니다.

![](images/2026-12-11-FSD-Feature-Sliced-Design-6/2.png)

처음부터 모든 코드를 FSD 구조로 바꾸려고 하기보다는 관련된 코드부터 조금씩 분리해 나가는 것도 좋은 방법입니다.

공식 문서에서도 기존 프로젝트를 FSD로 전환할 때 한 번에 모든 구조를 바꾸기보다는 App과 Shared부터 정리하고, 이후 나머지 Layer를 점진적으로 구성하는 방법을 안내하고 있습니다.

---

## **FSD를 사용하면서 느낀 점**

FSD를 처음 접했을 때는 기존에 사용하던 폴더 구조와 크게 다르지 않다고 생각했습니다.

하지만 Layer, Slice, Segment의 역할을 하나씩 살펴보면서 단순히 폴더를 나누는 것이 아니라 코드의 책임과 의존성을 함께 관리하는 방식이라는 것을 알게 되었습니다.

특히 기능별로 관련 코드를 모아 관리할 수 있다는 점과 다른 Layer의 코드를 참조할 때 규칙이 정해져 있다는 점이 인상적이었습니다.

반면 처음 구조를 설계할 때는 어떤 코드를 features에 두고 어떤 코드를 entities에 두어야 하는지 고민이 필요했습니다.

또한 작은 프로젝트에서는 오히려 폴더 구조가 복잡해질 수 있기 때문에 프로젝트의 규모와 상황에 맞게 적용하는 것이 중요하다고 느꼈습니다.

### **마치며**

이번에 FSD를 공부하면서 프론트엔드 프로젝트에서 폴더구조를 어떻게 구성하는지도 중요한 설계 과정이라는 것을 알게 되었습니다.

처음에는 단순히 코드를 정리하기 위한 폴더 구조라고 생각했지만 실제로는 Layer와 Slice를 통해 기능을 분리하고 의존성 규칙을 지키면서 프로젝트를 더 체계적으로 관리할 수 있다는 점을 배웠습니다.

앞으로 프로젝트를 진행하면서 FSD의 구조와 규칙을 적절하게 적용해보고, 프로젝트 규모에 맞는 코드 관리 방법도 계속 공부해 나가도록 하겠습니다. 감사합니다.

---

## **참고 자료**

-   [Feature-Sliced Design 공식 문서](https://feature-sliced.design/docs/get-started/overview)
-   [Layers](https://feature-sliced.design/docs/reference/layers)
-   [Slices and Segments](https://feature-sliced.design/docs/concepts/low-coupling)
-   [Public API](https://feature-sliced.design/docs/reference/public-api)
-   [FSD Tutorial](https://feature-sliced.design/docs/get-started/tutorial)
