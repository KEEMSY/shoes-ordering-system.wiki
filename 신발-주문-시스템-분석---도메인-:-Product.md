# 신발 주문 시스템 분석 - 도메인: Product 1차 설계 및 구현

상태: 완료

날짜: 2023-08-06

결정자: KEEMSY


<hr>

[Context](#context) | [Decision](#decision) | [Consequence](#consequence) | [개선해야 할 사항](#개선해야-할-사항)

<hr>

## **Context**

지난 [신발 주문 시스템 분석 - 도메인](https://github.com/KEEMSY/shoes-ordering-system/wiki/%EC%8B%A0%EB%B0%9C-%EC%A3%BC%EB%AC%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%B6%84%EC%84%9D---%EB%8F%84%EB%A9%94%EC%9D%B8) 에서 식별한 `Product`도메인에 기능적 요구사항은 다음과 같았다.

- `제품 관리`: 관리자(및 판매자) 가 제품을 추가, 수정(업데이트) 및 삭제할 수 있다.
- `상품 검색 및 필터링`: 사용자가 특정 상품을 찾을 수 있도록 검색 및 필터링 기능을 제공한다.
- `상품 상세 정보`: 상품명, 설명, 가격, 카테고리 등 각 상품에 대한 상세정보를 확인할 수 있어야 한다.

<br>

이에 대한 `Product` 도메인의 기능적 요구사항을 구체화하면서 추가적으로 확인 할 수 있는 기능적 요구사항을 식별하였다.

- `인기 상품 조회`: 인기 상품에 대한 검색 기능을 추가할 수 있다.
- `신발 외 상품`: 상품은 신발을 넘어 다른 다양한 상품을 판매 할 수 있다.


<br><hr>

## **Decision**

분석한 요구사항을 바탕으로 확장성을 핵심으로 개발을 진행한다.

- MemberKind 에 따라 접근할 수 있는 API를 제한하기위해 Spring Security 를 사용한다.

요구사항 구현과 관련하여, 발생할 수 있는 문제는 다음과 같이 식별했다.

- Spring Security 를 사용하기 위해, 로그인 기능을 먼저 개발되어야 한다.
- 한번에 너무 많은 상품을 조회 할 경우, DB에 부담이 될 수 있다.
- ORM(JPA)를 사용하면서, N+1 문제가 발생할 수 있다.

이를 해결하기 위해, 다음 방법들을 고려하여 애플리케이션의 확장성과 성능을 향상시킬 수 있을것으로 기대한다.

- Eager Loading 를 사용하여 N+1 문제를 해결한다.
- 자주 조회되는 상품을 캐싱하여 DB 부하를 줄인다.

<br>

추가적으로 Member 도메인 개발 이후, 좀더 클린아키텍처스러운 패키지 구조를 위해 패키지 구조를 변경한다.

- 기존: `Controller`, `DataAccess`, `Domain` `Messaging`
- 변경: `Adapater`, `Domain`, `Messaging`

Product 도메인 개발이 완료될 경우, 어느것이 더 표현력있는 패키지구조인지 Member 도메인과 비교하여 최종 패키지 구조를 결정한다.

<br><hr>

## **Consequence**

개발 전, 결정했던 사항들에서 변경된 사항들은 다음과 같다.

- 패키지 구조 변경 한다.(최종): `Adapater`, `Domain`
- MemberKind 에 따른 접근 제어: Member 도메인의 기능의 부재로, 해당 기능 개발 시, 함꼐 추가한다.

<hr>

### **Domain**

*[PR Link: Feature/product domain #2](https://github.com/KEEMSY/shoes-ordering-system/pull/2)*

요구사항을 구현하기 위해 다음과 같이 설계하고 구현하였다.

**Core**

- Entity: Product
- Event: ProductCreatedEvent, ProductUpdatedEvent
- ValueObject: ProductCategory, ProductId

<br>

> Product 엔터티의 비즈니스 규칙

- price 는 0.00 보다 작을 수 없다.
- productCategory 는 유효한 카테고리만 사용 가능하다.

<br><hr>

**Application**

사전 요구사항에서의 유스케이스는 4개이며, 각 특성에 따라 Command, Query 로 서비스를 나누어 개발하였으며, Handler를 통해 각 유스케이스를 처리하였다.

- CommandService: 제품 관리(생성, 수정)
- QueryService: 상품 검색(특정, 카테고리)

<br><hr>

**Adapter-In: WebAdapter**

*[PR Link: Feature/product adapter: Messaging, Web #5](https://github.com/KEEMSY/shoes-ordering-system/pull/5)*


도메일 설계 시 유스케이스의 특성에 따라 Command 와 Query 나눈것처럼 Controller 또한 CommandController 와 QueryController 로 구분하였다.

- CommandController: Product 생성 및 수정
- QueryController: 단일 Product 조회 및 카테고리에 따른 Product 조회

<br><hr>

**Adapter-Out: DataAccess**

*[PR Link: Feature/product adapter: DataAccess #3](https://github.com/KEEMSY/shoes-ordering-system/pull/3)*

영속성 계층에 대한 구현으로, 기본적인 JPA 와 현 상황에서는 복잡한 쿼리가 존재하지 않으나, 미래의 복잡한 쿼리의 사용을 위한 Querydsl 을 추가하였다.

- JPA: 기본적인 CRUD 및 간단힌 쿼리에 사용
- Querydsl: 복잡한 쿼리에 사용할 수 있도록 추가

<br><hr>

**Adapter-Out: Messaging**

*[PR Link: Feature/product adapter: Messaging, Web #5](https://github.com/KEEMSY/shoes-ordering-system/pull/5)*

Product 도메인 개발 간, 추가된 이벤트는 다음과 같으며, .avsc 파일을 통해 Avro 클래스를 생성하였다.

- create-product-request, update-product-request

<br><hr>

## **개선해야 할 사항**

> **피드백 사항**

PR 내 피드백 및 개인적인 피드백의 주요 사항들은 다음과 같았다.

- 패키지 구조 개선, 설명부족
- 유효성 검사의 위치
- 예외처리의 세분화(에러코드)
- 각 계층의 역할(책임)
- PR의 단위가 너무 크다.
- 프로젝트가 기능에 비해 너무 장황하다.

<br>

> **셀프 리뷰**

이전 Member도메인에서는 내부계층(Application, Domain)만 테스트 하였으나, Product 개발 간 진행하지 않았던 외부계층(어댑터계층; 웹계층, 영속성 계층 등)에 대한 테스트 진행하였다.

- Product(Command/Query)ServiceTest(웹계층 테스트), ProductPersistenceAdapterTest(영속성 어댑터) 진행

하지만 여전히 부족한 부분이 존재한다.

- 외부계층에 해당하는 메시징 어댑터에 대한 테스트가 존재하지 않는다.
- 웹 어댑터의 경우, 해당 클래스의 이름의 개선이 필요해보인다.

<br>

피드백 사항들과 개발 진행 간 진행한 고민을 고려해볼 때, 사용하는 객체의 책임과 생성기준을 좀 더 명확하게 정의할 필요가 보인다.

- 객체의 책임에 따라 생성하는 규칙을 통해 클래스 및 해당 계층의 역할을 쉽게 이해할 수 있다.
- 생성 기준을 정의함으로써, 불필요한 복잡도를 줄이고, 복잡해졌을 경우, 보다 쉽게 유지관리 할 수 있다.