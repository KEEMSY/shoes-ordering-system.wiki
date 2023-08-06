# 신발 주문 시스템 분석 - 도메인: Member

[Context](#context) | [Decision](#decision) | [Consequence](#consequence) | [개선해야 할 사항](#개선해야-할-사항)

<hr>

완료 

## **Context**

지난 [신발 주문 시스템 분석 - 도메인](https://github.com/KEEMSY/shoes-ordering-system/wiki/%EC%8B%A0%EB%B0%9C-%EC%A3%BC%EB%AC%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%B6%84%EC%84%9D---%EB%8F%84%EB%A9%94%EC%9D%B8) 에서 식별한 `Member`(과거 User) 도메인에 기능적 요구사항은 다음과 같았다.

- `사용자 등록`: 사용자가 피룡한 정보를 제공하여 새 계정을 만들 수 있다.
- `사용자 인증`: 보안 로그인 매커니즘을 구현하여 사용자를 인증한다.
- `개인 정보 설정`: 사용자가  주소, 전화번호 및 상태, 유저 타입 등 프로필을 관리할 수 있다.

<br>

이에 대한 `Member` 도메인의 기능적 요구사항을 구체화하면서 추가적으로 확인 할 수 있는 기능적 요구사항을 식별하였다.

- `주문 조회`: 사용자가 주문한 상품에 대한 주문 상태를 조회할 수 있다.
- `결제 정보 관리`: 사용자가 주문 결제에 사용할 결제 정보를 등록, 수정, 삭제 할 수 있다.

<br>

기능 요구사항을 구현함 뿐만아니라 `도메인 주도 설계`를 고려하여, Member 도메인을 설계해야한다.

- 모든 계층의 의존성이 도메인 계층을 향한다는 측면에서 `클린아키텍처(Ports and Adapter)` 의 적용을 고려할 수 있다.

<br><hr>

## **Decision**

식별한 기능적 요구사항을 반영하기 위해, `Member` 도메인의 `application` 와 `core` 를 다음 기준을 통해 구분지어 구현한다.

- `application`: core 내의 도메인 구성 요소를 활용하여 비즈니스 로직(요구사항)을 구현한다.
- `core`: 도메인 로직을 모델링하는데 중점을 둔다.(필수 도메인 개념을 확인 할 수 있다.)

<br>

개발 진행 간, `Entity`, `Value Object`, `Domain Event` 및 `Exception` 을 개발하며, 공통으로 사용될 수 있는 정보는 `Common` 에 작성한다.

<br>

> **domain-core 설계**

`Entity`, `Value Object` 를 식별하고, 식별한 `Entity` 의 도메인 로직 설계 및 `Domain Event` 를 구분한다.

- `Entity`: Member
- `Value Object`: MemberId, MemberStatus, MeberKind, StreetAddress
- `Domain Event`: MemberCreatedEvent, MemberChangedEvent

<br>

추가적으로 `MemberDomainService` 를 통해 도메인 로직을 캡슐화한다.

<br>

> **domain-application 설계**

기능 요구사항을 구현하는 Service를 구현하기 위한 `Dto`, `Mapper`, `Ports` 를 식별한다.

<br>

아키텍처 구조는 `클린아키텍처(Ports and Adapters)` 를 적용한다.

- `input port`, `output port`, `Adapter` 를 구분하고, 모든 계층의 의존성이 `Domain` 계층을 향하도록 설계한다.

<br>

개발 진행 간 다음 사항은 고려되었으나 선택되지 못했다.

- 설계적인 부분에 집중하여, 인증 부분은 지금 개발하는 것이 아닌, 추후에 개발하기로 하였다.(모든 기술을 처음 직접 사용해보는 만큼 선택과 집중을 하는 것이 좋다고 판단하였다.)
- Member 도메인에서 활용할 수 있는 추가 식별한 기능은 해당 도메인이 개발된 후, domain-application을 통해 개발을 진행하기로 결정하였다.(현재 Member 도메인에서 각 도메인을 설계하고 작업하려고했으나, 중복되고 모놀리식 아키텍처의 장점(중복을줄인다.)를 잃어버리는 것이라 판단하여 하지 않았다.)

<br><hr>

## **Consequence**

![flow](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fqywjo%2FbtskQRDcx0e%2FZc52x65S7cKDA1hc4F25R0%2Fimg.png)

`Request` 를 `MemberController`(웹 어댑터)에서 받아들이고, `input port` 인 `applicationService` 를 통해 도메인 계층에 접근한다.

- 의존성은 반드시 `Domain-Core` 를 향한다.

<br>

> **스켈레톤(템플릿) 구성**

![package structure](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbABcKX%2FbtskVLiZdIE%2FehmaOy7NCWetciwrv1UM0K%2Fimg.png)

앞으로 추가적으로 개발될 템플릿을 확립한다. 기본적으로 `Controller`, `Data Access`, `Domain`, `Messaging` 의 하위 패키지구조를 갖는다.

- **Controller**

  `MVC패턴`에서 `Presentation` 계층으로도 불리는 `Controller` 계층은 `웹 어댑터`로써, 외부 요청을 받아들이며, `input port` 로 `내부 도메인(Domain-Core)`을 호출한다.

  - `Exception` 의 경우 Controller 와 분리하여 관리한다.
  
- **Data Access**

  영속성을 담당하는 패키지로 `DB` 와 관련된 `JPA Repository` 가 존재한다. `MVC패턴` 에서의 `Model` 에 해당한다. 하지만, 현 아키텍처에서 MVC 패턴과의 차이점으로는, Data Access 가 의존성의 최종 종착지가 아닌, Domain에 의존한다는 것이다.

  - `entity`, `adapter`, `mapper`, `repository` 의 하위 패키지가 존재한다.

- **Domain**

  모든 계층의 의존성은 Domain으로 향하며, 도메인 계층은 외부 계층과는 분리되어야한다. 수정되어야 할 이유가 1가지가 되도록 설계한다. 도메인 에서는 식별한 도메인을 활용할 수 있는 `Service` 가 존재한다.

  - `Application`, `Core` 의 하위 패키지가 존재한다.
    - `Application` 은 내부에 `config`, `dto`, `handler`, `helper`, `mapper`, `ports` 의 추가 하위 패키지를 갖으며, 클린아키텍처(Ports and Adapters)애 따라 패키지를 구성한다.
    - `Core` 는 `entity`, `event`, `exception`, `valueobject` 의 추가 하위 패키지를 갖으며, 분석한 도메인에 따라 도메인을 설계한다.

- **Messaging**

  이벤트 기반 아키텍처를 준수하기 위한, Messaging 관련 모듈이 모여있다. 이와 관련하여, 현 프로젝트에서는 `kafka` 를 사용한다.

  - `listener`, `mapper`, `publisher` 의 하위 패키지가 존재하며, listener 의 경우 구독하는 이벤트가 없을 경우 비어있을 수 있다.
  - 각 `Topic` 별 `MessagePublisher` 를 따로 구분지어 관리한다.


<br><hr>

## **개선해야 할 사항**

*[PR Link: Feature/member #1 ](https://github.com/KEEMSY/shoes-ordering-system/pull/1)*

나의 미숙함으로 인해 PR 및 코드리뷰의 어려움이 존재했다. 어려움에도 불구하고 리뷰어들로부터 소중한 피드백을 받았고, 소중한 피드백에 관한 나의 계획은 다음과 같다.

<br>

### **1. 테스트의 부족**

Member 도메인 개발을 진행하면서, 다음 테스트를 진행했다.

- `MemberTest`: 도메인로직 검증
- `MemberApplicationServiceTest`: 애플리케이션(유스케이스) 로직 검증

이에 대하여, 다음 테스트의 추가를 피드백 받았다.

- `ApplicationService` 에서 사용하는 `Handler`, `Helper` 에 대한 테스트
- 영속성 계층에 대한 테스트(초기 ApplicationService 를 테스트 할 때, 영속성 계층인 `Repositoy` 를 `Mocking` 했다.)

피드백을 바탕으로, 다음 개발에서부터는 추가 테스트를 포함할 것이다.

<br>

### **2. 흐름이 존재하는 로직에 대한 시퀀스다이어그램 추가**

프로젝트의 흐름을 이해하기 쉽도록 시퀀스다이어그램을 작성하였다.

- `Controller -> ApplicationService -> DomainService -> Domain` 의 흐름을 나타내는 시퀀스 다이어 그램을 사용하였다.

하지만, 이는 세부 사항을 이해하는데는 큰 도움이 되지 못하였다.

- 각 계층에는  `Handler`, `Helper` 가 존재하며, 각각의 처리 흐름이 존재한다.
- 이에 대한 테스트마저 존재하지 않아 이해하는데 다소 어려움이 존재한다.

띠라서, 프로젝트의 처리 흐름에 대한 이해를 높이기 위해 이러한 구성 요소를 포함하는 보다 자세한 시퀀스 다이어그램을 만드는 작업을 할 것이다.

<br>

### **3. PR 의 단위가 너무 크다.(변경사항이 너무 많다.)**

첫 개발로 인한 내용으로 변경사항이 `+6724` 이나 되었다.

- 개발은 한번에 다 올라가야한다는 내 잘못된 생각으로 발생하였다.
- 이는 리뷰어에게 부담스러운 규모이며, 작업 내용을 파악하는데 어려움이된다.

<br>

다음 개발부터는 PR을 세분화한다.

- `Branch` 를 세분화 하여, 각 계층 별 PR을 작성한다.

더 작세 나눠진 PR을 통해 좀 더 구체적인 피드백 및 소통을 하고 이에 따른 개선할 것이다.