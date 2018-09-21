# FAQ
Welcome to the API-FAQ wiki!

### 연결이 끊기거나 데이터 분실의 경우
* Japan Cloud 서버를 사용해 주시기 바랍니다.

### 서명 실패의 경우
* 검사 key의 유효성 여부, 복사된 값의 정확성 여부, IP의 화이트 리스트 여부를 확인합니다.
* 타임 스탬프(Time Stamp)가 UTC 시간으로 설정되어 있는지 확인합니다.
* Parameter가 문자 순서에 따라 정렬되었는지 확인합니다.
* 코딩을 확인합니다.
* 서명이 base64 코딩인지 여부를 확인합니다.
* URL 서명 필드의 URL 코딩 여부를 확인합니다.
* Get이 form으로 제출되었는지 여부를 확인합니다.
* Post의 URL이 서명 필드를 보유했는지 여부와, Post의 데이터 형식이 json 형식인지 여부를 확인합니다.

### login-required로 응답된 경우
* Accountid가 Accounts 인터페이스로 Response 되었는지 여부를 확인하며, UID는 조회하지 않습니다.
* Post 요청이 비즈니스 Parameter를 서명에 포함하여 집계한 것이 아닌지 여부를 확인합니다.
* Get 요청이 Parameter를 ASCII 코드 표 순서대로 정렬했는지 여부를 확인합니다.

### gateway-inter-error로 응답된 경우
* POST 요청이 header에서 Content-Type:application/json 성명 된 것인지 확인합니다.

### 주문번호로 해당 주문서 조회가 불가능한 경우 
* 두가지 단계의 기존 주문 인터페이스를 사용한 경우, 새로운 POST /v1/order/orders/place 인터페이스를 통해 주문해 주시기 바랍니다.

### 서명 완료 후 간헐적인 검사 실패의 경우
* URL 코드에 최종 서명 결과가 기입되지 않은 것입니다.
