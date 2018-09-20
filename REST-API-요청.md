# REST API 요청

1. 접속주소

* Huobi Global (Huobi Pro) 웹 사이트: 
  - 시세 : [https://api.huobi.pro/market](https://api.huobi.pro/market)
  - 거래 : [https://api.huobi.pro/v1](https://api.huobi.pro/v1)

* HADAX 웹 사이트: 
  - 시세 : [https://api.hadax.com/market](https://api.hadax.com/market) 
  - 거래 : [https://api.hadax.com/v1](https://api.hadax.com/v1)

2. Content-Type은 두가지로 분류됩니다. POST 요청 Head 정보의 Content-Type은 반드시 Application/json로 설정해야 하며, 
GET 요청 Head 정보의 Content-Type은 반드시 Application/x-www-form-urlencoded로 설정해야 합니다. 
(중국 내 유저분들께서는 Accept-Language:zh-cn으로 설정하는 것을 추천 드립니다).

3. 모든 요청 Parameter는 API 설명에 따라 Parameter Package를 진행합니다.

4. Package 완료된 Parameter의 API 요청은 POST 또는 GET의 방식을 통해 서버에 제출됩니다.

5. 후오비 웹사이트에서 요청을 처리한 후 해당 결과값을 JSON 형식으로 회신합니다.

6. HTTPS 요청을 사용해 주시기 바랍니다.

7. 각 인터페이스별 Frequency는 10초에 100회로 제한됩니다(거래 API만 포함되며, 시세 API는 제한되지 않습니다).

8. 자산 상세 정보의 조회 순서가 ‘현재 사용자의 모든 계정 조회’에서 ‘지정 계정의 잔액 조회’로 변경되었습니다.

9. Huobi Global (Huobi Pro) 웹 사이트에서 거래되고 있는 모든 거래 페어를 지원합니다.
