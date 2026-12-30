# CS 정리

프론트엔드 개발과 연결되는 컴퓨터 과학, 웹 플랫폼, 런타임, 네트워크, 보안, 클라우드 기초를 주제별로 정리합니다.

## Table of Contents

- [Frontend Core](#frontend-core)
- [Testing](#testing)
- [Backend](#backend)
- [Cloud & Data](#cloud--data)
- [Storage](#storage)
- [AI & Tool Use](#ai--tool-use)
- [Development Tools](#development-tools)
- [Network](#network)
- [Security](#security)
- [Architecture](#architecture)
- [Certificate](#certificate)

## Frontend Core

- [JavaScript](FE/Javascript.md)
  - 데이터 타입과 동등 비교
  - 함수, 클래스, 클로저
  - 스코프, scope chain, shadowing, TDZ
  - 객체 프로퍼티 접근과 구조 분해 할당의 선택 기준
  - 이벤트 루프와 비동기 통신
  - React에서 자주 사용하는 JavaScript 문법
  - 클린코드
  - 런타임 구조
  - 성능 측정
- [undefined와 null: 값의 부재와 기본값 처리](FE/UndefinedNull.md)
- [JavaScript this 바인딩](FE/ThisBinding.md)
  - 현대 프론트엔드에서 this를 만나는 사용 사례: 미디어 콜백과 레거시 React·jQuery
- [TypeScript](FE/Typescript.md)
  - 기본 타입
  - 인터페이스
  - any, unknown, never
  - 제네릭
  - React를 위한 타입스크립트
  - TypeScript 7.0 네이티브 컴파일러와 마이그레이션
- [React](FE/React.md)
  - 왜 React인가?
  - 프레임워크, 라이브러리, 커뮤니티와 React Native 생태계
  - JSX
  - Virtual DOM과 Fiber
  - 클래스 컴포넌트와 함수 컴포넌트
  - 렌더링
  - 메모이제이션
  - Effect
  - useEffect, Effect 생명주기와 의존성 배열
- [React 19 use API](FE/ReactUse.md)
- [useImperativeHandle: 자식이 ref로 공개할 기능 정하기](FE/UseImperativeHandle.md)
- [React Activity: 상태를 유지하며 화면과 Effect 관리하기](FE/ReactActivity.md)
- [Lifting State Up: 상태 끌어올리기](FE/LiftingStateUp.md)
- [Provider 패턴: React Context로 값과 기능 제공하기](FE/ProviderPattern.md)
- [리스트 가상화 (List Virtualization)](FE/ListVirtualization.md)
- [Intersection Observer](FE/IntersectionObserver.md)
- [여러 탭과 창 사이의 통신: BroadcastChannel과 postMessage](FE/CrossTabCommunication.md)
- [히스토리 스택과 렌더링 방식별 뒤로·앞으로 가기](FE/BrowserHistory.md)
- [편집기의 Undo / Redo: 상태 이력과 작업 단위](FE/EditorUndoRedo.md)
- [비활성 탭의 생명주기와 메모리 회수](FE/BackgroundTabLifecycle.md)
- [TanStack Router](FE/TanStackRouter.md)
- [Atomic Design](FE/AtomicDesign.md)
- [Feature-Sliced Design](FE/FSD.md)
- [Headless UI: Radix Primitives와 shadcn/ui](FE/HeadlessUI.md)
- [HTML](FE/HTML.md)
- [DOM](FE/DOM.md)
- [jQuery 기초: 레거시 코드 읽기](FE/jQuery.md)
- [Browser Rendering](FE/BrowserRendering.md)
- [CSS transition과 transform](FE/CSSTransitionTransform.md)
- [브라우저 키보드 입력 처리](FE/KeyboardInput.md)
- [이벤트 위임](FE/EventDelegation.md)
- [Drag and Drop: 순서 변경과 그룹 이동](FE/DragAndDrop.md)
- [브라우저 Gamepad와 Joystick 입력 처리](FE/GamepadInput.md)
- [브라우저의 오디오 재생과 일시정지](FE/BrowserAudio.md)
- [Event Loop](FE/EventLoop.md)
- [AbortController](FE/AbortController.md)
- [Race Condition: 공유 상태의 경쟁과 비동기 응답 순서](FE/RaceCondition.md)
- [Ky](FE/Ky.md)
- [File System Access API](FE/FileSystemAccess.md)
- [브라우저에서 Native Application 실행하기](FE/BrowserNativeAppLaunch.md)
- [Next.js](FE/Next.js/next.js.md)
  - CSR, SSR, SSG
  - Hydration과 Hydration Mismatch
  - Server Component와 Client Component
  - `'use client'` 경계와 Server Component 조합
  - Server Component와 SSR 비교
  - Streaming, Suspense와 loading.tsx
- [Next.js 14.2 이후 주요 변경사항](FE/Next.js/version-updates.md)
  - [Async Request APIs](FE/Next.js/async-request-apis.md)
  - [Server Actions](FE/Next.js/server-actions.md)
  - [Next Server와 배포 구조](FE/Next.js/next-server.md)
- [App Router](FE/Next.js/app-router.md)
  - Parallel Routes와 named slots
  - Intercepting Routes와 URL 기반 modal
- [Next.js Dashboard App 실습](FE/Next.js/dashboard-app/README.md)
  - Chapter 1: Getting Started
  - Chapter 2: CSS Styling
  - Chapter 3: Optimizing Fonts and Images
  - Chapter 4: Creating Layouts and Pages
- [SEO](SEO/SEO.md)
- [State Management](FE/StateManagement.md)
  - Client State와 Server State
  - Zustand와 TanStack Query
  - [TanStack Query Hydration API](FE/TanStackQueryHydration.md)
- [Monorepo](FE/Monorepo.md)

## Testing

- [Cypress](FE/Cypress.md)
- [Storybook](FE/Storybook.md)

## Backend

- [Supabase](Backend/Supabase.md)
- [Java](Backend/Java.md)
- [Spring](Backend/Spring.md)
- [NestJS, Fastify, Hono: 역할과 실행 환경 비교](Backend/NestFastifyHono.md)
- [Microservice Architecture](Backend/Microservices.md)
- [Monolith and Modular Monolith](Backend/ModularMonolith.md)
- [Database Basics](Backend/DatabaseBasics.md)
- [Database Relationships](Backend/DatabaseRelationships.md)
- [Database / JDBC / MyBatis](Backend/Database.md)
- [DB Sequence](Backend/DatabaseSequence.md)
- [Redis](Backend/Redis.md)
- [UUID / GUID](Backend/UUID.md)
- [Idempotency](Backend/Idempotency.md)

## Cloud & Data

- [AWS](Cloud/AWS.md)
- [Amazon Bedrock: 관리형 AI 모델 호출 기초](Cloud/AmazonBedrock.md)
- [Google Cloud & Looker](Cloud/GoogleCloud.md)

## Storage

- [SSD 스케줄링과 내부 동작](ComputerScience/SSD.md)
- [Fenwick Tree](ComputerScience/FenwickTree.md)

## AI & Tool Use

- [ADE (Agentic Development Environment)](AI/AgenticDevelopmentEnvironment.md)
- [AX and AI Integration](AI/AgentExperience.md)
- [Aside Browser: 브라우저 에이전트의 작업 실행](AI/AsideBrowser.md)
- [ego(lite): 에이전트와 함께 사용하는 브라우저](AI/EgoLite.md)
- [Claude Code Mods: 이벤트와 UI를 확장하는 플러그인](AI/ClaudeCodeMods.md)
- [FDE: 고객 환경에서 문제를 해결하는 엔지니어](AI/ForwardDeployedEngineer.md)
- [Function Calling](AI/FunctionCalling.md)
- [상시형 AI 에이전트: dots, Grok Bot, Pickle](AI/AlwaysOnAgents.md)
- [DCI와 DR-DCI: 에이전트의 문서 조사와 작업 공간 확장](AI/DCI.md)
- [온디바이스 AI: 인터넷 없이 어디까지 가능한가?](AI/OnDeviceAI.md)
- [Hermes Agent](AI/HermesAgent.md)
- [Jev: 텍스트 생성 대신 구조화된 판단을 반환하는 AI](AI/Jev.md)
- [LLM Guardrails](AI/LLMGuardrails.md)
- [AI 슬롭: 생성 여부보다 콘텐츠의 품질과 가치](AI/AISlop.md)
- [AI 생성 콘텐츠의 출처와 C2PA](AI/C2PA.md)
- [AI Abstention: 근거가 부족할 때 답변 보류하기](AI/AIAbstention.md)
- [과적합과 할루시네이션](AI/OverfittingHallucination.md)
- [Test-Time Compute (추론 시점 연산)](AI/TestTimeCompute.md)
- [Computer Use와 Skydive](AI/ComputerUseSkydive.md)
- [AI의 아첨(Sycophancy): 동의보다 근거](AI/AISycophancy.md)
- [LLM 평가(Evals): 기대 행동을 반복해서 검증하기](AI/LLMEvals.md)
- [지속 학습: 새 능력을 배우면서 기존 능력 유지하기](AI/ContinualLearning.md)
- [전이 학습 (Transfer Learning)](AI/TransferLearning.md)
- [에이전트 Sandbox: 실행 환경의 접근 범위 제한하기](AI/AgentSandbox.md)
- [LLM Wiki와 Second Brain](AI/LLMWiki.md)
- [Grill Me: 구현 전에 설계 결정 명확히 하기](AI/GrillMe.md)
- [컨텍스트 압축 (Context Compaction)](AI/ContextCompaction.md)
- [LLM 캐시 히트: Prompt Caching과 입력 연산 재사용](AI/LLMCacheHit.md)
- [Loop Engineering](AI/LoopEngineering.md)
- [MCP Transport: stdio, SSE, Streamable HTTP](AI/MCPTransport.md)
- [Ontology](AI/Ontology.md)
- [OpenCode](AI/OpenCode.md)
- [Prompt Injection과 LLM 서비스의 신뢰 경계](AI/PromptInjection.md)
- [Sovereign AI](AI/SovereignAI.md)

## Development Tools

- [API와 SDK의 차이](Tools/APIAndSDK.md)
- [Git Worktree와 Branch의 차이](Tools/GitWorktree.md)
- [uvx](Tools/uvx.md)

## Network

- [네트워크 기초](네트워크/네트워크.md)
- [Gateway](네트워크/Gateway.md)
- [Forward Proxy와 Reverse Proxy](네트워크/Proxy.md)
- [Cache-Control](네트워크/CacheControl.md)
- [Keep-Alive](네트워크/KeepAlive.md)
- [NFC: 가까이 대서 데이터를 주고받는 원리](네트워크/NFC.md)

## Security

- [보안 기초](보안/보안.md)
- [CSRF](보안/CSRF.md)
- [Software Supply Chain Attack](보안/SoftwareSupplyChainAttack.md)

## Architecture

- [패턴과 아키텍처](패턴/Pattern.md)
- [CRDT: 동시에 수정한 데이터를 같은 상태로 병합하기](FE/CRDT.md)

## Certificate

- [정보처리기사 이론](정보처리기사/정보처리기사_이론.md)
- [정보처리기사 프로그래밍](정보처리기사/정보처리기사_프로그래밍.md)
