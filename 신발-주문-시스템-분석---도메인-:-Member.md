# 신발 주문 시스템 분석 - 도메인: Member

진행 중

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

기능 요구사항을 구현함 뿐만아니라 도메인 주도 설계를 고려하여, Member 도메인을 설계해야한다.

<br><hr>

## **Conclusion**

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


<br><hr>

## **Decision**


