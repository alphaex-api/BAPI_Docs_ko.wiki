# HOME

현재 apikey 신청과 수정관련 작업은 “계정-API관리” 페이지에서 작업해 주시기 바랍니다.
후오비 Pro와 HADAX에서 거래중인 모든 거래 페어를 지원합니다.

자주 묻는 질문은 [FAQ](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/FAQ)를 참고해 주시기 바랍니다.

우수한 maker 전략으로 거래량이 많은 사용자분들을 장기적인 market maker 프로젝트에 참여하는 것을 환영합니다. 
고객님의 후오비 계정에 30BTC 이상으로 환산되는 자산을 보유하고 계실 경우 아래 정보를 [MM_service@huobi.com](mailto:MM_service@huobi.com)으로 보내주시기 바랍니다.
(market maker 프로젝트는 수수료 쿠폰 할인, VIP, 거래량 관련 이벤트 및 어떠한 형식의 페이백 이벤트가 지원되지 않습니다).

* Uid(페이백 또는 레퍼럴과 관련되어 있지 않은 uid)
* 기타 거래 플랫폼을 증명할 수 있는 maker 거래량 캡쳐 화면 (예: 30일간 거래 체결량 또는 VIP 등급 등)

WebSocket시세API
----------------
후오비 Pro와 HADAX에 적용됩니다.
* [WebSocket API 소개](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/WebSocket-API-%EC%86%8C%EA%B0%9C)
* [WebSocket API 요청 및 구독](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/WebSocket-API-%EC%9A%94%EC%B2%AD-%EB%B0%8F-%EA%B5%AC%EB%8F%85)
* [WebSocket API Reference](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/WebSocket-API-Reference)
* [WebSocket API 오류코드](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/WebSocket-API-%EC%98%A4%EB%A5%98%EC%BD%94%EB%93%9C)
* 코드 예시: 
  - [Python3](https://github.com/huobiapi/Websocket-Python3-demo)
  - [Node.js](https://github.com/huobiapi/WebSocket-Node.js-demo)
  - [PHP](https://github.com/huobiapi/WebSocket-PHP-demo)
  - [CSharp](https://github.com/huobiapi/WebSocket-CSharp-demo)


REST시세, 거래API
-----------------
후오비 Pro와 HADAX에 적용됩니다.

* [REST API 소개](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-%EC%86%8C%EA%B0%9C)
* [REST API 서명인증](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-%EC%84%9C%EB%AA%85%EC%9D%B8%EC%A6%9D) 중요| 자세히 읽어주세요
* [REST API 요청](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-%EC%9A%94%EC%B2%AD) 필수 참고 자료
* [REST API Reference](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference)
* [REST API 오류코드](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-%EC%98%A4%EB%A5%98%EC%BD%94%EB%93%9C)
* 코드 예시:
  - [Python3](https://github.com/huobiapi/REST-Python3-demo)
  - [Node.js](https://github.com/huobiapi/REST-Node.js-demo)
  - [Java](https://github.com/huobiapi/REST-Java-demo)
  - [C#](https://github.com/huobiapi/REST-CSharp-demo) 
  - [Go](https://github.com/huobiapi/REST-GO-demo)
  - [PHP](https://github.com/huobiapi/REST-PHP-demo)
  - [C++](https://github.com/huobiapi/REST-Cpp-demo)
  - [Objective-C](https://github.com/huobiapi/REST-ObjectiveC-demo)
  - [QTC++](https://github.com/huobiapi/REST-QTCpp-demo)
  - [Python2.7](https://github.com/huobiapi/REST-Python2.7-demo)
  - [Ruby](https://github.com/huobiapi/REST-Ruby-demo)

하위 계정 API 관련 안내
-----------------------
* 하위 계정의 API Key는 현재 IP 연동이 불가능하며, 유효기간은 90일 (기존의 모계정 보안 정책과 동일)입니다.
* 하위 계정에서 개방되는 인터페이스는 전체 시세 인터페이스 및 다음과 같이 서명인증이 필요한 인터페이스를 모두 포함합니다. 
  기타 인터페이스는 하위 계정으로 접속이 불가능하며, 접속을 시도할 경우 error-code 403의 메시지가 나타납니다.

|메소드  |<center>인터페이스</center>                         | <center>설명</center>             |
|--------|----------------------------------------------------|-----------------------------------|
| POST   | [/v1/order/orders/place](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_orders_place)                           | 생성 및 주문 실행                 |
| POST   | [/v1/order/orders/{order-id}/submitcancel](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_orders_orderid_submitcancel)         | 단일 주문 철회                    |
| POST   | [/v1/order/orders/batchcancel](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_orders_batchcancel)                     | 대량 주문 철회                    |
| POST   | [/v1/order/orders/batchCancelOpenOrders](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_orders_batchCancelOpenOrders)           | 현재 위탁 주문 철회               |
| GET    | [/v1/order/orders/{order-id}](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_orders_orderid)                      | 단일 주문 상세정보 조회           |
| GET    | [/v1/order/orders](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_orders)                                 | 현재 위탁, 위탁 내역 조회         |
| GET    | [/v1/order/openOrders](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_openOrders)                             | 현재 위탁 주문 조회               |
| GET    | [/v1/order/matchresults](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_matchresults)                           | 체결 조회                         |
| GET    | [/v1/order/orders/{order-id}/matchresults](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_order_orders_order-id_matchresults)         | 어떤 주문의 체결 상세 내역 조회   |
| GET    | [/v1/account/accounts](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_account_accounts)                             | 현재 사용자의 모든 계정 조회      |
| GET    | [/v1/account/accounts/{account-id}/balance](https://github.com/alphaex-api/BAPI_Docs_ko/wiki/REST-API-Reference#v1_account_accounts_account-id_balance)        | 지정 계정의 잔액 조회             |

