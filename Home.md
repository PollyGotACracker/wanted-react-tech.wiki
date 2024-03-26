# 사전 과제
- [제출 링크](https://github.com/summerdidi/wanted-pre-onboarding-frontend-challenge-19/issues/23)

## 과제 1
- https://github.com/PollyGotACracker/wanted-react-tech-assignment

## 과제 2
1. DOM과 Virtual DOM을 설명해주세요.
- DOM 은 브라우저에서 웹 페이지를 구성하는 트리 형태의 모델로, 객체 요소인 tag 를 통해 문서의 구조 및 내용을 표현합니다. Virtual DOM 은 UI 업데이트를 최적화하기 위해 사용하는 기술로, 상태 변경 전후의 버전을 비교하여 변경 사항을 실제 DOM 에 적용합니다.

2. 리액트의 특징을 설명해주세요.
- React 는 SPA 방식의 애플리케이션 개발에 적합한 라이브러리입니다. 재사용 가능한 컴포넌트로 UI를 구성하며, state 와 props 를 활용한 단방향 데이터 바인딩이 가능합니다. JSX 문법을 사용해 선언형 UI를 구성하며, Virtual DOM 을 통해 화면을 효율적으로 렌더링할 수 있습니다.

3. flux 패턴에 대하여 설명해주세요.
- Flux 패턴은 React 및 Redux 의 핵심으로, 기존 MVC 패턴과 달리 데이터를 단방향으로 전달하므로 흐름이 명확하고 예측하기 쉽습니다. 사용자 상호작용이나 이벤트가 발생하면 view 에서 변경할 데이터와 요청 타입을 포함하는 action 을 생성합니다. 허브 역할을 하는 dispatcher 는 모든 store 에 action 을 전달하며, store 는 action 에 따라 데이터를 변경합니다. view 는 이를 감지하고 변경 사항을 업데이트합니다.

4. 상태관리에 대하여 설명해주세요.
- 상태 관리란 애플리케이션에서 동적 데이터의 변화를 예측 가능하도록 관리하는 것입니다. 이를 통해 불필요한 리렌더링을 방지하고 코드의 일관성과 유지보수성을 높일 수 있습니다.

