# 신발 주문 시스템 분석 - 도메인: Order

상태: 진행 중

날짜: 2023-08-10

결정자: KEEMSY

<br><hr>

[Context](#context) | [Decision](#decision) | [Conclusion](#conclusion) | [개선해야 할 사항](#개선해야-할-사항)

<hr>

## **Context**

지난 [신발 주문 시스템 분석 - 도메인](https://github.com/KEEMSY/shoes-ordering-system/wiki/%EC%8B%A0%EB%B0%9C-%EC%A3%BC%EB%AC%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%B6%84%EC%84%9D---%EB%8F%84%EB%A9%94%EC%9D%B8) 에서 식별한 `Order`도메인에 기능적 요구사항은 다음과 같았다.

- `주문 배치`: 사용자가 장바구니에 제품을 추가하고 주문 할 수 있다.(여러 상품을 주문 함께 주문할 수 있다.)
- `주문 추적`: 사용자는 주문 상태를 추적할 수 있다.
- `주문내역`: 사용자별 주문 내역을 저장 및 표시한다.

<br><hr>

## **Decision**

분석한 요구사항과  `민첩성` 과 `유연성` 핵심으로 개발을 진행한다.

- 지난 도메인 개발 경험 상 기능오류 및 수정이 빈번하게 일어나므로, 쉽게 변경할 수 있어야한다.


<br>

추가적으로, Product 도메인 개발이 완료되고, 최종 결정된 패키지 구조는 다음과 같다.

- 패키지 구조: `Adapater`, `Domain`
  
  ```
    └── specific-domain
       ├── adapter
       │   ├── in
       │   │   └── controller
       │   │       ├── exception
       │   │       └── rest
       │   └── out
       │       ├── dataaccess
       │       │   ├── adapter
       │       │   ├── entity
       │       │   ├── mapper
       │       │   └── respository
       │       │       └── impl
       │       └── messaging
       │           ├── mapper
       │           └── publisher
       └── domain
           ├── application
           │   ├── ApplicationServiceImpl.java
           │   ├── QueryServiceImpl.java
           │   ├── config
           │   ├── dto
           │   │   ├── DTOException.java
           │   │   ├── create
           │   │   ├── track
           │   │   └── update
           │   ├── handler
           │   ├── helper
           │   ├── mapper
           │   └── ports
           │       ├── input
           │       │   ├─── service
           │       │   │    ├── ApplicationService.java
           │       │   │    └── QueryService.java
           │       │   └── message
           │       │        └── listener
           │       └── output
           │           ├── message
           │           │   └── publisher
           │           └── repository
           │               └── Repository.java
           └── core
               ├── DomainService.java
               ├── DomainServiceImpl.java
               ├── entity
               ├── event
               ├── exception
               └── valueobject
  ```

<br><hr>

## **Consequence**

진행 중

<br><hr>

## **개선해야 할 사항**

> **셀프 리뷰**