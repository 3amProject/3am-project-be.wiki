
## 1. 프로젝트 설명
- 기존의 [새벽다섯시 서비스](https://www.5am.co.kr/shop/calendar_shop.php)를 클론코딩하여, 건강한 야식을 제공하는 ‘새벽 세시’ 웹 서비스를 구현하는 프로젝트입니다.

<br/>

## 2. 프로젝트 목표
- API 정의서를 작성해 Backend와 Frontend 간 효과적으로 소통하고 일정을 조율해나가는 훈련을 한다.
- 서비스 기획에 따라 사용자(User), 상품(Product)와 장바구니(Cart), 주문 정보(OrderDetail, Order) 테이블을 설계하고 ERD를 작성하며, 설계에 따라 SQL문을 작성해 DB와 연동한다.
- Spring Security 로그인을 통해, 모두에게 열린 페이지와 인증된 사용자만 접근할 수 있는 페이지를 구분한다.
- JWT를 활용한 사용자에게 인증과 인가를 부여한다.
- Axios를 통해 프론트와 통신하여 적절한 response값을 전달하는 API를 설계 및 구현한다.
- 적절하지 않은 요청 시, Validation을 하여 필요한 예외처리나 ResponseDto를 통해 FAIL 메시지를 프론트에 전달한다.
- 인증된 사용자만 이용할 수 있는 장바구니, 주문 서비스를 구현한다.
- 사용자의 마이페이지에서 회원 정보와 주문 내역을 조회하고, 회원정보를 수정할 수 있다.

<br/>

## 3. 프로젝트 기간
- 2021.12.27 - 2021.02.11 (일일 5시간)

<br/>

## 4. 참여 인원 : 총 3명
- Backend : 전예지, 이동은
- Frontend : 김소형

<br/>

## 5. 개발 환경
- Programming Language : Java, JavaScript(ES6)
- DBMS : MySQL
- Framework / Library : Spring Boot, MyBatis, Spring Security React.js, Styled Component
- OS : Windows , MacOS
- Tools : STS4, VSCode, IntelliJ, Git / Github, Notion, Slack

<br/>

## 6. 주요 기능
- JWT / Spring Security 회원가입 / 로그인
- 회원정보 조회 / 수정
- 상품 리스트 조회
- 배송일, 상품 선택 후 장바구니 담기 및 조회
- 장바구니에 담긴 상품 수량 추가 / 차감
- 장바구니에 담긴 개별 상품 삭제 / 전체 상품 삭제
- 장바구니에 담긴 상품 주문
- 주문 내역 조회

<br/>

## 7. 담당 구현 파트
- Frontend
    - 김소형
        - 회원가입 페이지
        - 로그인 페이지(회원/비회원)
        - 회원 정보 조회 페이지(유저 정보, 주문 정보)
        - 회원 정보 수정 페이지
        - 메인 페이지(달력, 상품 리스트)
        - 장바구니 페이지
        - 주문 페이지(회원/비회원)
        - 비회원 주문 완료 페이지
        - 비회원 주문 조회 페이지
- Backend
    - 이동은
        - 회원가입
        - 회원정보 수정
        - 상품 리스트 조회(메인화면)
        - 장바구니에 담기
        - 비회원 주문내역 조회
    - 전예지
        - Spring Security 로그인
        - 마이페이지 회원정보 / 주문내역 조회
        - 장바구니 조회
        - 주문페이지에서 주문정보 조회
            - 주문자 정보 ( 이름, 주소, 전화번호, 이메일 )
            - 배송 상품 정보 ( 주문 날짜, 배송 날짜, 상품명, 가격, 수량, 총 수량, 총 가격 )


## 8. 프로젝트 계획
- ### [WIKI - Plan](https://github.com/3amProject/3am-project-fe/wiki/Plan)
