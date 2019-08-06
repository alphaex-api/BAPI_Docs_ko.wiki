# FAQ
Welcome to the API-FAQ wiki!

### 연결이 끊기거나 데이터 분실의 경우
* Japan Cloud 서버를 사용해 주세요.

### 서명 실패의 경우
* 검사 key의 유효성 여부, 복사된 값의 정확성 여부, IP의 화이트 리스트 여부를 확인해주세요.
* 타임 스탬프(Time Stamp)가 UTC 시간으로 설정되어 있는지 확인해주세요.
* Parameter가 문자 순서에 따라 정렬되었는지 확인해주세요.
* 코딩을 확인해주세요.
* 서명이 base64 코딩인지 확인해주세요.
* URL 서명 필드의 URL 코딩 여부를 확인해주세요.
* Get이 form으로 제출되었는지 확인해주세요.
* Post의 URL이 서명 필드를 보유했는지 확인해주세요.
* Post의 데이터 형식이 json 형식인지 확인해주세요.

### Login-required로 응답된 경우
* Accountid가 Accounts 인터페이스로 Response 되었는지 확인해주세요.
* Get 요청이 Parameter를 ASCII 코드 표 순서대로 정렬했는지 확인해주세요.

### Gateway-inter-error로 응답된 경우
* POST 요청이 header에서 Content-Type:application/json 서명된 것인지 확인해주세요.

### 서명 완료 후 간헐적인 검사 시 실패의 경우
* URL 코드에 최종 서명 결과가 기입되어 있는지 확인해주세요.

### /v2로 시작하는 API 접속 시 오류가 발생하는 경우
* 레퍼런스 확인 후 해당 API 주소가 /v1로 시작하는지 확인해주세요.

### Demo 코드로 실행 시 오류가 발생하는 경우
* 접속 URL이 "api-cloud.huobi.co.kr"로 되어있는지 확인해주세요.
* 서명인증 참조: 링크

### Access Key는 무엇인가요?
* 후오비 코리아에서 신청한 "나의 API Key" 중 "Access Key"를 의미합니다.

### Secret key는 무엇인가요?
* Secret Key는 API Key를 신청할 때만 볼 수 있습니다.
* SecretKey는 계정 보안과 밀접한 관계가 있으므로 어떠한 경우에도 타인에게 노출하는 것을 금지합니다.

### Account-id는 무엇인가요?
* Account-id는 고유한 계정 ID로 /v1/account/accounts를 통해 조회 가능합니다.
* Account-id는 UID와 상이합니다.

### 요청한 API가 오류 코드를 응답하는 경우
* 해당 오류 코드를 참조해주세요.
* 문의 사항은 고객센터를 통해 아래 양식에 따라 문의해주세요.
  - 이름, UID, 연락처, 문의 내용(필수기재: 요청 URL, 요청 헤더, 에러 메시지)

### 통합 심도는 무엇인가요?
* 일정 호가의 precision 내에서 주문한 내역은 통합되어 표시됩니다. 통합 심도는 표시되는 방식만 변경되는 것이며, 실제 체결 가격은 변하지 않습니다.
> "type" Details

| Value | Description
| --- | --- |
| step0 | 시장 심도 통합 없음 |
| step1 | 통합 수준 = 정밀도 * 10 |
| step2 | 통합 수준 = 정밀도 * 100 |
| step3 | 통합 수준 = 정밀도 * 1000 |
| step4 | 통합 수준 = 정밀도 * 10000 |
| step5 | 통합 수준 = 정밀도 * 100000 |

### 매수평균가를 제공하는 API를 알고 싶습니다.
* 현재 매수평균가를 제공하는 API는 제공하지 않습니다.

### API의 거래금액을 확인하고 싶습니다.
* v1/order/orders API의 price에 해당합니다.
* Response 데이터 source가 API인 데이터입니다.

### 후오비 글로벌 API와의 차이점이 무엇인가요?
* 후오비 코리아의 계정과 데이터를 이용할 수 있고, 코리아 회원만의 수수료 혜택(담당자와 별도 협의)등을 받을수 있습니다.

### API Key 유효기간이 있나요?
* IP 주소를 연동하지 않은 경우 API Key의 유효기간은 90일입니다.
* 유효기간 만료일 전에 메일과 SMS로 새로운 API Key 발급 안내 메시지가 전송됩니다.
