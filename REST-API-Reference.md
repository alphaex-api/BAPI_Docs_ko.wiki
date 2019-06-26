# REST API Reference

Header의 User Agent는 반드시 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'로 설정해 주시기 바랍니다.
Symbol 규칙: 기축 코인+가격 표시 코인. 예를 들어 BTC/USDT의 경우, symbol은 btcusdt이며, ETH/BTC의 경우, symbol은 ethbtc가 됩니다. 이러한 방식으로 적용하여 사용해 주시기 바랍니다.


### 인터페이스 리스트

인터페이스 데이터 유형 | 요청 방법                                                                                       | 유형  | 서명 필요 여부 | 하위계정 사용 가능 여부 | 설명      
-----------------------|-------------------------------------------------------------------------------------------------|-------|----------------|-------------------------|-----------
시장 시세              | [GET /market/history/kline](#market_history_Kline)                                              | GET   | N              | Y                       | Kline        
시장 시세              | [GET /market/detail/merged](#market_detail_merged)                                              | GET   | N              | Y                       | 24시간 거래 및 최적의 호가 취합 시세 스크롤(각 symbol)
시장 시세              | [GET /market/tickers](#market_tickers)                                                          | GET   | N              | Y                       | 전체 symbol의 거래 시세
시장 시세              | [GET /market/depth](#market_depth)                                                              | GET   | N              | Y                       | 시장 심도 시세(각symbol)
시장 시세              | [GET /market/trade](#market_trade)                                                              | GET   | N              | Y                       | 각symbol의 최신 체결 내역
시장 시세              | [GET /market/history/trade](#market_history_trade)                                              | GET   | N              | Y                       | 각 symbol의 대량 체결 내역
시장 시세              | [GET /market/detail](#market_detail)                                                            | GET   | N              | Y                       | 24시간 거래 시세 취합 스크롤(각symbol)
거래 상품 정보         | [GET /v1/common/symbols](#v2_beta_common_symbols)                                                    | GET   | N              | Y                       | 거래 상품의 가격 계산 코인과 precision
거래 상품 정보         | [GET /v2/beta/common/currencies](#v2_beta_common_currencies)                                                | GET   | N              | Y                       | 거래 코인 리스트
시스템 정보            | [GET /v1/common/timestamp](#v1_common_timestamp)                                                | GET   | N              | Y                       | 현재 시스템 시간 조회
계정 정보              | [GET /v1/account/accounts](#v1_account_accounts)                                                | GET   | Y              | Y                       | 사용자의 모든 계정 상태 조회
계정 정보              | [GET /v1/account/accounts/{account_id}/balance](#v2_account_accounts_account_id_balance)         | GET   | Y              | Y                       | 지정 계정의 잔액 조회
거래                   | [POST /v1/order/orders/place](#v1_order_orders_place)                                           | POST  | Y              | Y                       | 주문           
거래                   | [POST /v1/order/orders/{order-id}/submitcancel](#v1_order_orders_orderid_submitcancel)         | POST  | Y              | Y                       | 각 Order-id로 주문 1개 철회
거래                   | [POST /v1/order/orders/batchcancel](#v1_order_orders_batchcancel)                               | POST  | Y              | Y                       | 각order-id로 대량 주문 철회(up to 50)
거래                   | [POST /v1/order/orders/batchCancelOpenOrders](#v1_order_orders_batchCancelOpenOrders)           | POST  | Y              | Y                       | 각 주문 조건 별 대량 주문 철회(up to 100)
사용자 주문 정보       | [GET /v1/order/orders/{order-id}](#v1_order_orders_orderid)                                    | GET   | Y              | Y                       | order-id로 주문 상세정보 조회
사용자 주문 정보       | [GET /v1/order/orders/{order-id}/matchresults](#v1_order_orders_orderid_matchresults)           | GET   | Y              | Y                       | order-id로 주문 체결 상세정보 조회
사용자 주문 정보       | [GET /v1/order/orders](#v1_order_orders)                                                        | GET   | Y              | Y                       | 현재 사용자 위탁 주문 또는 위탁 내역 주문 조회 (up to 100)
사용자 주문 정보       | [GET /v1/order/matchresults](#v1_order_matchresults)                                            | GET   | Y              | Y                       | 현재 사용자 체결 주문, 체결 내역 조회
사용자 주문 정보       | [GET /v1/order/openOrders](#v1_order_openOrders)                                                | GET   | Y              | Y                       | 현재 사용자 미 체결 주문 조회(up to 500)
입출금                 | [POST /v1/dw/withdraw/api/create](#v1_dw_withdraw_api_create)                                   | POST  | Y              | N                       | 출금 신청
입출금                 | [POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel](#v1_dw_withdrawvirtual_withdrawid_cancel)   | POST  | Y              | N                       | 출금 신청 철회
입출금                 | [GET /v1/query/deposit-withdraw](#v1_query_depositwithdraw)                                     | GET   | Y              | N                       | 입출금 내역 조회
마진거래               | [POST /v1/dw/transfer-in/margin](#v1_dw_transferin_margin)                                      | POST  | Y              | N                       | 코인 간 거래 계정에서 마진 거래 계정으로 이체
마진거래               | [POST /v1/dw/transfer-out/margin](#v1_dw_transferout_margin)                                    | POST  | Y              | N                       | 마진 거래 계정에서 코인간 거래 계정으로 이체
마진거래               | [POST /v1/margin/orders](#v1_margin_orders)                                                     | POST  | Y              | N                       | 대차(借贷) 신청
마진거래               | [POST /v1/margin/orders/{order-id}/repay](#v1_margin_orders_orderid_repay)                      | POST  | Y              | N                       | 대차(借贷) 반환
마진거래               | [GET /v1/margin/loan-orders](#v1_margin_loanorders)                                             | GET   | Y              | N                       | 대차(借贷) 내역 조회
마진거래               | [GET /v1/margin/accounts/balance](#v1_margin_accounts_balance)                                  | GET   | Y              | N                       | 마진 거래 계정 잔액 조회
ETF스왑 인/아웃        | [GET /etf/swap/config](#etf_swap_config)                                                        | GET   | Y              | N                       | ETF스왑 인/아웃의 기본 정보, ETF스왑 인/아웃 상태 및 ETF성분 구조 조회
스왑 인/아웃           | [POST /etf/swap/in](#etf_swap_in)                                                               | POST  | Y              | N                       | 사용자는 본 인터페이스를 통해 일정 수량의 ETF스왑 인 가능
스왑 인/아웃           | [POST /etf/swap/out](#etf_swap_out)                                                             | POST  | Y              | N                       | 사용자는 본 인터페이스를 통해 일정 수량의 ETF 스왑 아웃 가능
스왑 인/아웃           | [GET /etf/list](#etf_list)                                                                      | GET   | Y              | N                       | 최대 100개의 ETF 스왑 인/아웃 작업의 상세 내역 조회 가능.
스왑 인/아웃           | [GET /quotation/market/history/kline](#quotation_market_history_kline)                          | GET   | N              | N                       | ETF 순자산의 Kline
모자 계정              | [POST /v1/subuser/transfer](#v1_subuser_transfer)                                               | POST  | Y              | N                       | 모계정에서 모계정과 하위계정 사이의 이체(transfer) 진행
모자 계정              | [GET /v1/subuser/aggregate-balance](#v1_subuser_aggregatebalance)                               | GET   | Y              | N                       | 모계정에서 모든 하위계정의 각 코인 별 자산 누적 잔액 조회
모자 계정              | [GET /v1/account/accounts/{sub-uid}](#v1_account_accounts_subuid)                               | GET   | Y              | N                       | 모계정에서 어떤 하위계정의 각 코인 별 잔액 및 각 계정 유형의 잔액 조회


### 시장 시세

시세 인터페이스 호출 시, get Parameter를 추가해 주시고 key는 AccessKeyId로, value는 웹사이트에서 apikey의 accesskey로 신청해 주시기 바랍니다.

예: 
<pre><code>
https://api-cloud.huobi.co.kr/market/history/kline?period=1day&size=200&symbol=btcusdt&AccessKeyId=fff-xxx-ssss-kkk
</code></pre>


<a id="market_history_Kline"> GET /market/history/Kline Kline 데이터 얻기 </a>
------------------------------------------

요청 Parameter:


Parameter 명칭     | 필수여부  | 유형    | 설명                          | 기본값     | 값의 범위
-------------------|-----------|---------|-------------------------------|------------|----------------------------
symbol             | true      | string  | 거래쌍                        |            | btcusdt, bchbtc, rcneth ...
period             | true      | string  | K라인유형                     |            | 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1year
size               | false     | integer | 얻은 수량                     | 150        | 1,2000

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위
------------------|------------|---------|--------------------------------------------------------------|--------------------
status            | true       | string  | 처리 결과 요청                                               | "ok" , "error"
ts                | true       | number  | Response 생성 시점, 단위: 1/1000sec                          | 
tick              | true       | object  | KLine 데이터                                                 | 
ch                | true       | string  | 데이터가 속한 channel，형식： market.$symbol.kline.$period   | 

data 설명:

<pre><code>
"data": [
{
    "id": K라인id,
    "amount": 체결 량,
    "count": 체결 수,
    "open": 시가,
"close": 종가, K라인이 제일 늦은 시간일 때의 최신 체결 가격.
"low": 최저가,
    "high": 최고가,
    "vol": 체결 액, 즉 sum(각 체결 가격 * 해당 체결 량)
  }
]
</code></pre>

Response 요청 예시:

<pre><code>
/* GET /market/history/kline?period=1day&size=200&symbol=btcusdt */
{
  "status": "ok",
  "ch": "market.btcusdt.kline.1day",
  "ts": 1499223904680,
  "data": [
{
    "id": 1499184000,
    "amount": 37593.0266,
    "count": 0,
    "open": 1935.2000,
    "close": 1879.0000,
    "low": 1856.0000,
    "high": 1940.0000,
    "vol": 71031537.97866500
  },
// more data here
]
}

/* GET /market/history/kline?period=not-exist&size=200&symbol=ethusdt */
{
  "ts": 1490758171271,
  "status": "error",
  "err-code": "invalid-Parameter",
  "err-msg": "invalid period"
}

/* GET /market/history/kline?period=1day&size=not-exist&symbol=ethusdt */
{
  "ts": 1490758221221,
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid size, valid range: [1,2000]"
}

/* GET /market/history/kline?period=1day&size=200&symbol=not-exist */
{
  "ts": 1490758171271,
  "status": "error",
  "err-code": "invalid-Parameter",
  "err-msg": "invalid symbol"
}
</code></pre>



<a id="market_detail_merged"> GET /market/detail/merged 취합 시세 얻기(Ticker) </a>
------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위
------------------|------------|---------|--------------------------------------------------------------|--------------------
symbol            | true       | string  | 거래 페어                                                    | btcusdt, bchbtc, rcneth ...


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위
------------------|------------|---------|--------------------------------------------------------------|--------------------
status            | true       | string  | 처리 결과 요청                                               | "ok" , "error"
ts                | true       | number  | 생성 시점 Response, 단위: 밀리 세컨드                        | 
tick              | true       | object  | Kline 데이터                                                 | 
ch                | true       | string  | 데이터가 속한 channel, 형식: market.$symbol.detail.merged    | 

tick 설명:

<pre><code>
"tick": {
    "id": Kline id,
    "amount": 체결 량,
    "count": 체결 건수,
    "open": 시가,
    "close": 종가, K라인이 제일 늦은 시간일 때의 최신 체결 가격.
    "low": 최저가,
    "high": 최고가,
    "vol": 체결 액, 즉 sum(각 체결 가격 * 해당 체결 량)
    "bid": [1 매수가, 1 매수량],
    "ask": [1 매도가, 1 매수량]
  }
</code></pre>

Response 요청 예시:

<pre><code>
/* GET /market/detail/merged?symbol=ethusdt */
{
"status":"ok",
"ch":"market.ethusdt.detail.merged",
"ts":1499225276950,
"tick":{
  "id":1499225271,
  "ts":1499225271000,
  "close":1885.0000,
  "open":1960.0000,
  "high":1985.0000,
  "low":1856.0000,
  "amount":81486.2926,
  "count":42122,
  "vol":157052744.85708200,
  "ask":[1885.0000,21.8804],
  "bid":[1884.0000,1.6702]
  }
}

/* GET /market/detail/merged?symbol=not-exist */
{
  "ts": 1490758171271,
  "status": "error",
  "err-code": "invalid-Parameter",
  "err-msg": "invalid symbol”
}
</code></pre>


<a id="market_tickers">GET /market/tickers</a>
--------------------

<pre><code>
{  
    "status":"ok",
    "ts":1510885463001,
    "data":[  
        {  
            "open":0.044297,      // 일별 Kline 시가
            "close":0.042178,     // 일별 Kline 종가
            "low":0.040110,       // 일별 Kline 최저가
            "high":0.045255,      // 일별 Kline 최고가
            "amount":12880.8510,  // 24시간 체결 량
            "count":12838,        // 24시간 체결 건수
            "vol":563.0388715740, // 24시간 체결 액
            "symbol":"ethbtc"     // 거래 페어
        },
        {  
            "open":0.008545,
            "close":0.008656,
            "low":0.008088,
            "high":0.009388,
            "amount":88056.1860,
            "count":16077,
            "vol":771.7975953754,
            "symbol":"ltcbtc"
        }
    ]
}
</code></pre>

주의: 거래 페어 체결이 완료되지 않은 경우, 반환되는 데이터의 open, close, high,&nbsp;low, amount,&nbsp;count,&nbsp;vol 값은 모두 null입니다.


<a id="market_depth"> GET /market/depth Market Depth 데이터 얻기 </a>
------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위
------------------|------------|---------|--------------------------------------------------------------|--------------------
symbol            | true       | string  | 거래 페어                                                    | btcusdt, bchbtc, rcneth ...
type              | true       | string  | Depth 유형                                                   | step0, step1, step2, step3, step4, step5（통합 심도0-5）. step0 일 경우, 심도는 통합되지 않음

* 사용자가 ‘통합 심도’를 선택한 경우, 일정 호가의 precision 내에서 시장에 걸어 둔 주문은 통합되어 표시됩니다. 
  통합 심도는 표시되는 방식만 변경되는 것이며, 실제 체결 가격은 변하지 않습니다.

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위
------------------|------------|---------|--------------------------------------------------------------|--------------------
status            | true       | string  |                                                              | "ok" 또는 "error"
ts                | true       | number  | 생성 시점 Response, 단위: 밀리 세컨드                        | 
tick              | true       | object  | Kline 데이터                                                 | 
ch                | true       | string  | 데이터가 속한 channel, 형식: market.$symbol.depth.$type      | 

tick 설명:

<pre><code>
"tick": {
    "id": 메시지id,
    "ts": 메시지 생성 시간, 단위: 밀리 세컨드,
    "bids": 매수,[price(체결가), amount(체결 량)], price에 따라 내림차순 정렬,
    "asks": 매도,[price(체결가), amount(체결 량)], price에 따라 오름차순 정렬
  }
</code></pre>

Response 요청 예시:

<pre><code>
/* GET /market/depth?symbol=ethusdt&type=step1 */
{
  "status": "ok",
  "ch": "market.btcusdt.depth.step1",
  "ts": 1489472598812,
  "tick": {
    "id": 1489464585407,
    "ts": 1489464585407,
    "bids": [
      [7964, 0.0678], // [price, amount]
      [7963, 0.9162],
      [7961, 0.1],
      [7960, 12.8898],
      [7958, 1.2],
      [7955, 2.1009],
      [7954, 0.4708],
      [7953, 0.0564],
      [7951, 2.8031],
      [7950, 13.7785],
      [7949, 0.125],
      [7948, 4],
      [7942, 0.4337],
      [7940, 6.1612],
      [7936, 0.02],
      [7935, 1.3575],
      [7933, 2.002],
      [7932, 1.3449],
      [7930, 10.2974],
      [7929, 3.2226]
    ],
    "asks": [
      [7979, 0.0736],
      [7980, 1.0292],
      [7981, 5.5652],
      [7986, 0.2416],
      [7990, 1.9970],
      [7995, 0.88],
      [7996, 0.0212],
      [8000, 9.2609],
      [8002, 0.02],
      [8008, 1],
      [8010, 0.8735],
      [8011, 2.36],
      [8012, 0.02],
      [8014, 0.1067],
      [8015, 12.9118],
      [8016, 2.5206],
      [8017, 0.0166],
      [8018, 1.3218],
      [8019, 0.01],
      [8020, 13.6584]
   ]
  }
}

/* GET /market/depth?symbol=ethusdt&type=not-exist */
{
  "ts": 1490759358099,
  "status": "error",
  "err-code": "invalid-Parameter",
  "err-msg": "invalid type"
}
</code></pre>


<a id="market_trade"> GET/market/trade Trade Detail 데이터 얻기 </a>
-----------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위
------------------|------------|---------|--------------------------------------------------------------|--------------------
symbol            | true       | string  | 거래 페어                                                    | btcusdt, bchbtc, rcneth ...

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위
------------------|------------|---------|--------------------------------------------------------------|--------------------
status            | true       | string  |                                                              | "ok" 또는 "error"
ts                | true       | number  | Response 생성 시점, 단위: 밀리 세컨드                        | 
tick              | true       | object  | Trade 데이터                                                 | 
ch                | true       | string  | 데이터가 속한 channel, 형식: market.$symbol.trade.detail     |

tick 설명:
<pre><code>
"tick": {
    "id": 메시지id,
    "ts": 최신 체결 시간,
    "data": [
      {
        "id": 체결id,
        "price": 체결가,
        "amount": 체결 량,
        "direction": 주동적인 체결 방향,
        "ts": 체결 시간
      }
    ]
  }
</code></pre>


Response 예시:

<pre><code>
/* GET /market/trade?symbol=ethusdt */
{
  "status": "ok",
  "ch": "market.btcusdt.trade.detail",
  "ts": 1489473346905,
  "tick": {
    "id": 600848670,
    "ts": 1489464451000,
    "data": [
      {
        "id": 600848670,
        "price": 7962.62,
        "amount": 0.0122,
        "direction": "buy",
        "ts": 1489464451000
      }
    ]
  }
}

/* GET /market/trade?symbol=not-exist */
{
  "ts": 1490759506429,
  "status": "error",
  "err-code": "invalid-Parameter",
  "err-msg": "invalid symbol"
}
</code></pre>


<a id="market_history_trade"> GET /market/history/trade 최근 거래 내역 대량 얻기 </a>
---------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                              |  기본값  | 값의 범위
------------------|------------|---------|---------------------------------------------------|----------|--------------------
symbol            | true       | string  | 거래 페어                                         |          | btcusdt, bchbtc, rcneth ...
size              | false      | integer | 거래 내역 데이터 얻기                             | 1        | [1, 2000]

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위       | Parameter명칭
------------------|------------|---------|--------------------------------------------------------------|-----------------|---------
status            | true       | string  |                                                              |                 | ok, error 
ch                | true       | string  | 데이터가 속한 channel, 형식: market.$symbol.trade.detail     |                 |
ts                | true       | integer | 발송 시간                                                    |                 | 
data              | true       | object  | 체결 내역                                                    |                 | 


data 설명:

<pre><code>
"data": {
    "id": 메시지id,
    "ts": 최신 체결 시간,
    "data": [
      {
        "id": 체결id,
        "price": 체결가,
        "amount": 체결 량,
        "direction": 주동적인 체결 방향,
        "ts": 체결 시간
      }
    ]
</code></pre>

Response 예시:

<pre><code>
/* GET /market/history/trade?symbol=ethusdt */
{
    "status": "ok",
    "ch": "market.ethusdt.trade.detail",
    "ts": 1502448925216,
    "data": [
        {
            "id": 31459998,
            "ts": 1502448920106,
            "data": [
                {
                    "id": 17592256642623,
                    "amount": 0.04,
                    "price": 1997,
                    "direction": "buy",
                    "ts": 1502448920106
                }
            ]
        }
    ]
}
</code></pre>


<a id="market_detail"> GET /market/detail Market Detail 24시간 체결 량 데이터 얻기 </a>
------------------------------------------------------------

요청Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                              |  기본값  | 값의 범위
------------------|------------|---------|---------------------------------------------------|----------|--------------------
symbol            | true       | string  | 거래 페어                                         |          | btcusdt, bchbtc, rcneth ...

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
status            | true       | string  |                                                              | "ok" 또는 "error"
ts                | true       | number  | Response 생성 시점, 단위: 밀리 세컨드                        | 
tick              | true       | object  | Detail 데이터                                                | 
ch                | true       | string  | 데이터 소속의 channel，형식: market.$symbol.depth.$type      | 

tick 설명:

<pre><code>
  "tick": {
    "id": 메시지id,
    "ts": 24시간 통계 시간,
    "amount": 24시간 체결 량,
    "open": 24시간 푸쉬 체결가,
    "close": 현재 체결가,
    "high": 최근 24시간 최고가,
    "low": 최근 24시간 최저가,
    "count": 최근 24시간 누적 체결 건수,
    "vol": 최근 24시간 누적 체결 액, 즉 sum(매 건 체결가 * 해당 체결 량)
  }
</code></pre>

Response 예시:

<pre><code>
/* GET /market/detail?symbol=ethusdt */
{
  "status": "ok",
  "ch": "market.btcusdt.detail",
  "ts": 1489473538996,
  "tick": {
    "amount": 4316.4346,
    "open": 8090.54,
    "close": 7962.62,
    "high": 8119.00,
    "ts": 1489464451000,
    "id": 1489464451,
    "count": 9595,
    "low": 7875.00,
    "vol": 34497276.905760
  }
}

/* GET /market/detail?symbol=not-exists */
{
  "ts": 1490759594752,
  "status": "error",
  "err-code": "invalid-Parameter",
  "err-msg": "invalid symbol"
}
</code></pre>

# 퍼블릭 API

<a id="v2_beta_common_symbols"> GET /v1/common/symbols 지원하는 모든 거래 페어 및 precision 조회 </a>
------------------------------------------------------------------------

요청 Parameter: (무)

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
base-currency     | true       | string  | 기축 코인                                                    | 
quote-currency    | true       | string  | 가격 계산 코인                                               | 
price-precision   | true       | string  | 가격 precision 자릿수(0은 각 자릿수를 의미함)                | 
amount-precision  | true       | string  | 수량 precision 자릿수 (0은 자릿수를 의미하며, 거래 한도가 아님을 주의해 주세요)    |
symbol-partition  | true       | string  | 거래 zone                                                   | Main zone, innovation zone, bifurcation zone
symbol | true       | string | |
state | true       | string | 심볼의 상태 | online, offline, suspend
value-precision | true       | integer | 가격 계산 코인 자릿수 (값 = 가격 * 금액) |
min-order-amt | true       | long | 최소 주문 양 |
max-order-amt | true       | long | 최대 주문 양 |
min-order-value | true       | long | 최소 주문 금액 |
leverage-ratio | true       | int | the applicable leverage ratio |

Response 예시:

<pre><code>
/* GET /v1/common/symbols  */
{
  "status": "ok",
  "data": [
    {
      "base-currency":"etc",
      "quote-currency":"usdt",
      "price-precision":6,
      "amount-precision":4,
      "symbol-partition":"default",
      "symbol":"etcusdt",
      "state":"online",
      "value-precision":8,
      "min-order-amt":0.001,
      "max-order-amt":10000,
      "min-order-value":0.0001
    },
    {
      "base-currency":"ltc",
      "quote-currency":"usdt",
      "price-precision":6,
      "amount-precision":4,
      "symbol-partition":"main",
      "symbol":"ltcusdt",
      "state":"online",
      "value-precision":8,
      "min-order-amt":0.001,
      "max-order-amt":10000,
      "min-order-value":100,
      "leverage-ratio":4
    }
  ]
}
</code></pre>

<a id="v2_beta_common_currencies"> GET /v2/beta/common/currencies 지원하는 모든 코인 조회 </a>
----------------------------------------------------------

요청 Parameter:

(무)

Response 데이터:
currency list

Response 예시:
<pre><code>
/* GET /v2/beta/common/currencies */
{
  "status": "ok",
  "data": [
    "usdt",
    "eth",
    "etc"
  ]
}
</code></pre>

<a id="v1_common_timestamp"> GET /v1/common/timestamp 시스템 현재 시간 조회 </a>
------------------------------------------------

요청 Parameter:
(무)

Response 데이터:
시스템 타임 스탬프(time stamp)

Response 예시:
<pre><code>
/* GET /v1/common/timestamp */
{
  "status": "ok",
  "data": 1494900087029
}
</code></pre>


사용자 자산 API
================

<a id="v1_account_accounts"> GET /v1/account/accounts 현재 사용자의 모든 계정(즉, account-id) 조회 </a>
----------------------------------------------------------------------------------------------------

요청 Parameter:
(무)

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
id                | true       | long    | account-id                                                   | 
state             | true       | string  | 계정 상태                                                    | working：정상, lock：계정 잠김
type              | true       | string  | 계정 유형                                                    | Spot: 현물 계정, margin: 마진 계정, otc: OTC계정, point: 수수료 쿠폰 계정


Response 예시:
<pre><code>
/* GET /v1/account/accounts */
{
  "status": "ok",
  "data": [
    {
      "id": 100009,
      "type": "spot",
      "state": "working",
      "user-id": 1000
    }
  ]
}
</code></pre>

<a id="v2_account_accounts_account_id_balance"> GET /v2/account/accounts/{account_id}/balance  지정 계정 잔액 조회 </a>
----------------------------------------------------------------------

요청 Parameter

Parameter명칭     | 필수여부   | 유형    | 설명                                              |  기본값  | 값의 범위
------------------|------------|---------|---------------------------------------------------|----------|--------------------
account-id        | true       | string  | account-id를 path에 기입하면  GET /v1/account/accounts을 사용하여 얻을 수 있음  |          | 

* 본인의 계정 ID를 모를 경우, GET /v1/account/accounts으로 조회하시기 바랍니다.

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
id                | true       | long    | 계정 ID                                                      | 
state             | true       | string  | 계정 상태                                                    | Working: 정상, lock: 계정 잠김
type              | true       | string  | 계정 유형                                                    | Spot: 현물 계정, margin: 마진 계정, otc: OTC계정, point: 수수료 쿠폰 계정
list              | false      | Array   | 하위계정 배열                                                | 


list필드 설명

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
balance           | true       | string  | 잔액                                                         | 
currency          | true       | string  | 코인                                                         | 
type              | true       | string  | 유형                                                         | Trade: 거래잔액, frozen: 동결잔액


Response 예시:
<pre><code>
/* GET /v2/account/accounts/'account-id'/balance */
{
  "status": "ok",
  "data": {
    "id": 100009,
    "type": "spot",
    "state": "working",
    "list": [
      {
        "currency": "usdt",
        "type": "trade",
        "balance": "500009195917.4362872650"
      },
      {
        "currency": "usdt",
        "type": "frozen",
        "balance": "328048.1199920000"
      },
     {
        "currency": "etc",
        "type": "trade",
        "balance": "499999894616.1302471000"
      },
      {
        "currency": "etc",
        "type": "frozen",
        "balance": "9786.6783000000"
      }
     {
        "currency": "eth",
        "type": "trade",
        "balance": "499999894616.1302471000"
      },
      {
        "currency": "eth",
        "type": "frozen",
        "balance": "9786.6783000000"
      }
    ],
    "user-id": 1000
  }
}
</code></pre>


거래API
=======

<a id="v1_order_orders_place"> POST /v1/order/orders/place 주문하기 </a>
---------------------------------------------

요청 Parameter :

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
account-id        | true       | string  | 계정ID, accounts 방법을 사용하여 얻습니다.  코인 간 거래는 ‘spot’계정의 accountid를 사용하며, 대차 자산 거래는 ‘margin’계정의 accountid를 사용합니다.   |          |
amount            | true       | string  | 지정가 주문서는 주문 수량, 시장가 매수 주문서는 매수금액, 시장가 매도 주문서는 매도금액을 표시합니다.               |          |
price             | false      | string  | 주문 가격 및 시장가 주문서는 본 Parameter를 전달하지 않습니다.                                                |          |
source            | false      | string  | 주문서 출처                                               | Api, 차대 자산 거래를 사용할 경우, ‘margin-api’를 입력해 주시기 바랍니다. | 
symbol            | true       | string  | 거래 페어                                                 |          | btcusdt, bchbtc, rcneth ...
type              | true       | string  | 주문서 유형                                               |          | buy-market：시장가 매수, sell-market: 시장가 매도, buy-limit: 지정가 매수, sell-limit: 지정가 매도, buy-ioc：IOC매수, sell-ioc：IOC 매도, buy-limit-maker, sell-limit-maker(상세 설명은 하단 참조)


buy-limit-maker

* “주문 가격”&gt;=“시장 최저 매도가격”일 경우, 주문서 제출 후 시스템에서 해당 주문서를 거절합니다.
* “주문 가격”&lt;“시장 최저 매도가격”일 경우, 주문서 제출 후 시스템에서 해당 주문서를 접수합니다.

sell-limit-maker

* “주문 가격”&lt;=“시장 최고 매수가격”일 경우, 주문서 제출 후 시스템에서 해당 주문서를 거절합니다. 
* “주문 가격”&gt;“시장 최고 매수가격”일 경우, 주문서 제출 후 시스템에서 해당 주문서를 접수합니다.

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | false      | string  | 주문서ID                                                     | 

Response 예시:
<pre><code>
/* POST /v1/order/orders/place {
   "account-id": "100009",
   "amount": "10.1",
   "price": "100.1",
   "source": "api",
   "symbol": "ethusdt",
   "type": "buy-limit"
 } */
{
  "status": "ok",
  "data": "59378"
}
</code></pre>

<a id="v1_order_openOrders"> GET /v1/order/openOrders 현재 계정의 모든 미체결 주문서 조회하기 </a>
----------------------------------------------------------------

요청 Parameter:
“account-id” 및 “symbol” 를 동시에 지정하거나 두가지 모두 지정하지 않아야 합니다. 
두가지 모두 지정하지 않는 경우에는 최대 500개의 미체결 주문서가 Response되며, 주문서 번호에 따라 내림차순으로 정렬됩니다. 


Parameter명칭     | 필수여부   | 유형    | 설명                                              |  기본값  | 값의 범위
------------------|------------|---------|---------------------------------------------------|----------|--------------------
account-id        | true       | string  | 계정 ID                                           |          | 
symbol            | true       | string  | 거래 페어                                         |          | 단일 거래 페어 문자열, 디폴트는 조건에 부합하는 모든 미체결 주문서를 반환합니다.
side              | false      | string  | 주동적 거래 방향                                  |          | “buy”또는“sell”，디폴트는 조건에 부합하는 모든 미체결 주문서를 반환합니다.
size              | false      | int     | 모든 반환 기록 수                                 | 10       | [0,500]


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
id                | true       | long    | 주문 번호                                                    | 
symbol            | true       | string  | 거래 페어                                                    | 
price             | true       | string  | 주문 가격                                                    | 
created-at        | true       | int     | 주문 시간(밀리 세컨드)                                       | Unix타임 스탬프
type              | true       | string  | 주문 유형                                                    | buy-market, sell-market, buy-limit, sell-limit, buy-ioc, sell-ioc
filled-amount     | true       | string  | 주문 시간(밀리 세컨드)                                       | “부분 체결”이 아닌 주문서에 대해 본 필드는 0
filled-cash-amount| true       | string  | 체결 완료된 부분의 주문 가격(=체결 완료 량x주문 가격)        | ‘부분 체결’이 아닌 주문서에 대해 본 필드는 0
filled-fees       | true       | string  | 체결 완료된 부분에서 수금한 모든 수수료                      | ‘부분 체결’이 아닌 주문서에 대해 본 필드는 0
source            | true       | string  | 주문 출처                                                    | sys, web, api, app
state             | true       | string  | 해당 주문 상태                                               | Submitted(제출 완료), partial-filled(부분 체결), cancelling(취소 중)


Response 예시:
<pre><code>
/* GET /v1/orders/openOrders */
{
  "status": "ok",
  "data": [
    {
      "id": 5454937,
      "symbol": "ethusdt",
      "account-id": 30925,
      "amount": "1.000000000000000000",
      "price": "0.453000000000000000",
      "created-at": 1530604762277,
      "type": "sell-limit",
      "filled-amount": "0.0",
      "filled-cash-amount": "0.0",
      "filled-fees": "0.0",
      "source": "web",
      "state": "submitted"
    }
  ]
}
</code></pre>


<a id="v1_order_orders_orderid_submitcancel"> POST /v1/order/orders/{order-id}/submitcancel 각 Order-id로 주문 1개 철회 </a>
-------------------------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
order-id          | true       | string  | 주문 ID는 path에 입력해 주세요.                           |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | true       | string  | 주문 ID                                                      | 


Response 예시:

<pre><code>
/* POST /v1/order/orders/{order-id}/submitcancel */
{
  "status": "ok",//주의, OK가 회신 되면 주문 철회 요청이 성공적으로 접수되었음을 의미합니다. 주문서의 철회 성공 여부는 주문 조회 인터페이스에서 해당 주문 상태를 확인해 주시기 바랍니다.
  "data": "59378"
}
</code></pre>


<a id="v1_order_orders_batchcancel"> POST /v1/order/orders/batchcancel 대량 주문 철회 </a>
-------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
order-ids         | true       | list    | 주문 ID 리스트 철회                                       |          | 1회에 50개를 초과하지 않는 주문 id 표시


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | false      | map     | 주문 철회 결과                                               | 


Response 예시:

<pre><code>
/* POST /v1/order/orders/batchcancel */
{
  "order-ids": [
    "1", "2", "3"
  ]
}


{
  "status": "ok",
  "data": {
    "success": [
      "1",
      "3"
    ],
    "failed": [
      {
        "err-msg": "내역이 유효하지 않음",
        "order-id": "2",
        "err-code": "base-record-invalid"
      }
    ]
  }
}
</code></pre>

<a id="v1_order_orders_batchCancelOpenOrders"> POST /v1/order/orders/batchCancelOpenOrders 조건에 부합한 주문 대량 취소하기 </a>
----------------------------------------------------------------------------
요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
account-id        | true       | string  | 계정 ID                                                   |          | 
symbol            | false      | string  | 거래 페어                                                 |          | 단일 거래 페어 문자열, 디폴트는 조건에 부합하는 모든 미체결 주문서를 반환합니다.
side              | false      | string  | 주동적 거래 방향                                          |          | “buy”또는“sell”，디폴트는 조건에 부합하는 모든 미체결 주문서를 반환합니다.
size              | false      | int     | 모든 반환 기록 수                                         | 100      |  [0,100]


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
success-count     | true       | int     | 취소에 성공한 주문수                                         | 
failed-count      | true       | int     | 취소에 실패한 주문수                                         | 
next-id           | true       | long    | 취소 조건에 부합한 다음 주문 번호                            | 

<pre><code>
/* POST /v1/order/orders/batchCancelOpenOrders */
{
  "status": "ok",
  "data": {
    "success-count": 2,
    "failed-count": 0,
    "next-id": 5454600
  }
}
</code></pre>

<a id="v1_order_orders_orderid"> GET /v1/order/orders/{order-id} 어떠한 주문서 상세정보 조회하기 </a>
----------------------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
order-id          | true       | string  | 주문 ID는 path에 기입해 주세요.                           |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
account-id        | true       | long    | 계정 ID                                                      | 
amount            | true       | string  | 주문 수량                                                    | 
canceled-at       | false      | long    | 주문 철회 시간                                               | 
created-at        | true       | long    | 주문 생성 시간                                               | 
field-amount      | true       | string  | 체결 완료된 수량                                             | 
field-cash-amount | true       | string  | 체결 완료된 총 금액                                          | 
field-fees        | true       | string  | 체결 완료된 수수료(매수는 코인으로, 매도는 현금으로)         | 
finished-at       | false      | long    | 주문서가 동결 상태로 변한 경우, 체결 시간이 아니며 ‘철회 완료’ 상태를 포함 | 
id                | true       | long    | 주문ID                                                       | 
price             | true       | string  | 주문 가격                                                    | 
source            | true       | string  | 주문 출처                                                    | api
state             | true       | string  | 주문 상태                                                    | submitting, submitted 제출 완료, partial-filled 부분 체결, partial-canceled 부분 체결 철회, filled 체결 완료, canceled 철회 완료
symbol            | true       | string  | 거래 페어                                                    | btcusdt, bchbtc, rcneth ...
type              | true       | string  | 주문 유형                                                    | buy-market：시장가 매수, sell-market: 시장가 매도, buy-limit: 지정가 매수, sell-limit: 지정가 매도, buy-ioc：IOC매수, sell-ioc：IOC 매도, buy-limit-maker, sell-limit-maker(상세 설명은 하단 참조)


Response 예시:

<pre><code>
/* GET /v1/order/orders/{order-id} */
{
  "status": "ok",
  "data": {
    "id": 59378,
    "symbol": "ethusdt",
    "account-id": 100009,
    "amount": "10.1000000000",
    "price": "100.1000000000",
    "created-at": 1494901162595,
    "type": "buy-limit",
    "field-amount": "10.1000000000",
    "field-cash-amount": "1011.0100000000",
    "field-fees": "0.0202000000",
    "finished-at": 1494901400468,
    "user-id": 1000,
    "source": "api",
    "state": "filled",
    "canceled-at": 0,
    "exchange": "huobi",
    "batch": ""
  }
}
</code></pre>

<a id="v1_order_orders_orderid_matchresults"> GET /v1/order/orders/{order-id}/matchresults order-id로 주문 체결 상세정보 조회 </a>
---------------------------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
order-id          | true       | string  | 주문 ID는 path에 기입해 주세요                            |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
created-at        | true       | long    | 체결 시간                                                    | 
filled-amount     | true       | string  | 체결 수량                                                    | 
filled-fees       | true       | string  | 체결 수수료                                                  | 
id                | true       | long    | 주문 체결 내역 ID                                            | 
match-id          | true       | long    | Match ID                                                     | 
order-id          | true       | long    | 주문 ID                                                      | 
price             | true       | string  | 체결 가격                                                    | 
source            | true       | string  | 주문 출처                                                    | api
symbol            | true       | string  | 거래 페어                                                    | btcusdt, bchbtc, rcneth ...
type              | true       | string  | 주문 유형                                                    | buy-market：시장가 매수, sell-market: 시장가 매도, buy-limit: 지정가 매수, sell-limit: 지정가 매도, buy-ioc：IOC매수, sell-ioc：IOC 매도


Response 예시:
<pre><code>
/* GET /v1/order/orders/{order-id}/matchresults */
{
  "status": "ok",
  "data": [
    {
      "id": 29553,
      "order-id": 59378,
      "match-id": 59335,
      "symbol": "ethusdt",
      "type": "buy-limit",
      "source": "api",
      "price": "100.1000000000",
      "filled-amount": "9.1155000000",
      "filled-fees": "0.0182310000",
      "created-at": 1494901400435
    }
  ]
}
</code></pre>


<a id="v1_order_orders"> GET /v1/order/orders 현재 위탁, 위탁 내역 조회하시기 </a>
-----------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
symbol            | true       | string  | 거래 페어                                                 |          | btcusdt, bchbtc, rcneth ...
types             | false      | string  | 주문 유형 조합 조회, ‘,’를 사용해 구분합니다.             |          | buy-market：시장가 매수, sell-market: 시장가 매도, buy-limit: 지정가 매수, sell-limit: 지정가 매도, buy-ioc：IOC매수, sell-ioc：IOC 매도
start-date        | false      | string  | 개시일 조회. 날짜 형식은 yyyy-mm-dd.                      |          | 
end-date          | false      | string  | 종료일 조회. 날짜 형식은 yyyy-mm-dd.                      |          | 
states            | true       | string  | 주문 상태 조합 조회, ‘,’를 사용해 구분합니다.             |          | submitted 제출 완료, partial-filled 부분 체결, partial-canceled 부분 체결 철회, filled 체결 완료, canceled 철회 완료
from              | false      | string  | 개시 ID 조회                                              |          | 
direct            | false      | string  | 방향 조회                                                 |          | prev 앞으로, next 뒤로
size              | false      | string  | 내역 크기 조회                                            |          | 

Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
account-id        | true       | long    | 계정 ID                                                      | 
amount            | true       | string  | 주문 수량                                                    | 
canceled-at       | false      | long    | 주문 철회 신청 접수 시간                                     | 
created-at        | true       | long    | 주문 생성 시간                                               | 
field-amount      | true       | string  | 체결 완료 수량                                               | 
field-cash-amount | true       | string  | 체결 완료 총 금액                                            | 
field-fees        | true       | string  | 체결 완료 수수료(매수는 코인, 매도는 현금으로)               | 
finished-at       | false      | long    | 마지막 체결 시간                                             | 
id                | true       | long    | 주문 ID                                                      | 
price             | true       | string  | 주문 가격                                                    | 
source            | true       | string  | 주문 출처                                                    | api
state             | true       | string  | 주문 상태                                                    | submitting, submitted 제출 완료, partial-filled 부분 체결, partial-canceled 부분 체결 철회, filled 체결 완료, canceled 철회 완료
symbol            | true       | string  | 거래 페어                                                    | btcusdt, bchbtc, rcneth ...
type              | true       | string  | 주문 유형                                                    | buy-market：시장가 매수, sell-market: 시장가 매도, buy-limit: 지정가 매수, sell-limit: 지정가 매도, buy-ioc：IOC매수, sell-ioc：IOC 매도


Response 예시:

<pre><code>
/* GET /v1/order/orders */
{
  "status": "ok",
  "data": [
    {
      "id": 59378,
      "symbol": "ethusdt",
      "account-id": 100009,
      "amount": "10.1000000000",
      "price": "100.1000000000",
      "created-at": 1494901162595,
      "type": "buy-limit",
      "field-amount": "10.1000000000",
      "field-cash-amount": "1011.0100000000",
      "field-fees": "0.0202000000",
      "finished-at": 1494901400468,
      "user-id": 1000,
      "source": "api",
      "state": "filled",
      "canceled-at": 0,
      "exchange": "huobi",
      "batch": ""
    }
  ]
}
</code></pre>


<a id="v1_order_matchresults"> GET /v1/order/matchresults 현재 체결, 체결 내역 조회 </a>
-----------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
symbol            | true       | string  | 거래 페어                                                 | btcusdt, bchbtc, rcneth ...  | 
types             | false      | string  | 주문 유형 조합 조회, ','로 구분                           |          | buy-market：시장가 매수, sell-market: 시장가 매도, buy-limit: 지정가 매수, sell-limit: 지정가 매도, buy-ioc：IOC매수, sell-ioc：IOC 매도
start-date        | false      | string  | 개시일 조회. 날짜 형식은 yyyy-mm-dd.                      | -61 days | [-61day, now]
end-date          | false      | string  | 종료일 조회. 날짜 형식은 yyyy-mm-dd.                      | Now      | [start-date, now]
from              | false      | string  | 개시 ID 조회                                              | 주문 체결 내역 ID(최대값)   | 
direct            | false      | string  | 방향 조회                                                 | 기본값은 next이며， 체결 내역 ID는 큰 것부터 작은 것 순서대로 정렬  | prev 앞으로, next 뒤로
size              | false      | string  | 내역 크기 조회                                            | 100      | &lt;=100


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
created-at        | true       | long    | 체결 시간                                                    | 
filled-amount     | true       | string  | 체결 수량                                                    | 
filled-fees       | true       | string  | 체결 수수료                                                  | 
id                | true       | long    | 주문 체결 내역 ID                                            | 
match-id          | true       | long    | Match ID                                                     | 
order-id          | true       | long    | 주문 ID                                                      | 
price             | true       | string  | 체결가격                                                     | 
source            | true       | string  | 주문 출처                                                    | api
symbol            | true       | string  | 거래 페어                                                    | btcusdt, bchbtc, rcneth ...
type              | true       | string  | 주문 유형                                                    | buy-market：시장가 매수, sell-market: 시장가 매도, buy-limit: 지정가 매수, sell-limit: 지정가 매도, buy-ioc：IOC매수, sell-ioc：IOC 매도


Response 예시:
<pre><code>
/* GET /v1/orders/matchresults */
{
  "status": "ok",
  "data": [
    {
      "id": 29555,
      "order-id": 59378,
      "match-id": 59335,
      "symbol": "ethusdt",
      "type": "buy-limit",
      "source": "api",
      "price": "100.1000000000",
      "filled-amount": "0.9845000000",
      "filled-fees": "0.0019690000",
      "created-at": 1494901400487
    }
  ]
}
</code></pre>

* 대차 거래 API (중요: 대차 자산으로 거래하는 경우, 주문 인터페이스/v1/order/orders/place의 요청 Parameter source에 ‘margin-api’을 기입해 주시기 바랍니다.)
* 현재 USDT 거래 zone과 BTC 거래 zone의 거래 페어만 지원됩니다.


<a id="v1_dw_transferin_margin"> POST /v1/dw/transfer-in/margin 현물 계정에서 대차 계정으로 스왑 인(swap-in) </a>
---------------------------------------------------------------------------
<a id="v1_dw_transferout_margin"> POST /v1/dw/transfer-out/margin 대차 계정에서 현물 계정으로 스왑 아웃(swap-out) </a>
--------------------------------------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
symbol            | true       | string  | 거래 페어                                                 |          | 
currency          | true       | string  | 코인                                                      |          | 
amount            | true       | string  | 금액                                                      |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | true       | long    | 이체 ID                                                      | 


Response 예시:

<pre><code>
/* POST /v1/dw/transfer-in/margin 
{
  "symbol": "ethusdt",
  "currency": "eth",
  "amount": "1.0"
} */
{
  "status": "ok",
  "data": 1000
}
</code></pre>


<a id="v1_margin_orders"> POST /v1/margin/orders 대차 신청 </a>
--------------------------------

요청 Parameter

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
symbol            | true       | string  | 거래 페어                                                 |          | 
currency          | true       | string  | 코인                                                      |          | 
amount            | true       | string  | 금액                                                      |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | true       | long    | 주문 번호                                                    | 


Response 예시:
<pre><code>
/* POST /v1/margin/orders {
   "amount": "10.1",
   "symbol": "ethusdt",
   "currency": "eth"
} */
{
  "status": "ok",
  "data": 59378
}
</code></pre>


<a id="v1_margin_orders_orderid_repay"> POST /v1/margin/orders/{order-id}/repay 대차 반환 </a>
--------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
order-id          | true       | long    | 대차 주문 ID는 path에 입력해 주세요                       |          | 
amount            | true       | string  | 상환 량                                                   |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | true       | long    | 주문 번호                                                    | 


Response 예시:

<pre><code>
/* POST /v1/margin/orders/59378/repay {
   "amount": "10.1"
}*/
{
  "status": "ok",
  "data": 59378
}
</code></pre>


<a id="v1_margin_loanorders"> GET /v1/margin/loan-orders 대차 주문 </a>
-------------------------------------

요청 Parameter

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
symbol            | true       | string  | 거래 페어                                                 |          | 
start-date        | false      | string  | 시작일 조회, 날짜 형식은 yyyy-mm-dd.                      |          | 
end-date          | false      | string  | 종료일 조회, 날짜 형식은 yyyy-mm-dd.                      |          | 
states            | false      | string  | 상태                                                      |          | 
from              | false      | string  | 개시 ID 조회                                              |          | 
direct            | false      | string  | 방향 조회                                                 |          | prev 앞으로, next 뒤로
size              | false      | string  | 내역 크기 조회                                            |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
id                | true       | long    | 주문 번호                                                    | 
user-id           | true       | long    | 사용자 ID                                                    | 
account-id        | true       | long    | 계정 ID                                                      | 
symbol            | true       | string  | 거래 페어                                                    | 
currency          | true       | string  | 코인                                                         | 
loan-amount       | true       | string  | 대차 원금 총액                                               | 
loan-balance      | true       | string  | 미 반환 원금                                                 | 
interest-rate     | true       | string  | 이율                                                         |
interest-amount   | true       | string  | 이자 총액                                                    | 
interest-balance  | true       | string  | 미 반환 이자                                                 | 
created-at        | true       | long    | 대차 개시 시간                                               | 
accrued-at        | true       | long    | 최근 1회 이자 계산 시간                                      | 
state             | true       | string  | 주문 상태                                                    | created 미 대출, accrual 대출 완료, cleared 청산 완료, invalid 문제 있음


Response 예시:
<pre><code>
/* GET /v1/margin/loan-orders?symbol=btcusdt 

*/
{
  "status": "ok",
  "data": [
    {
      "loan-balance": "0.100000000000000000",
      "interest-balance": "0.000200000000000000",
      "interest-rate": "0.002000000000000000",
      "loan-amount": "0.100000000000000000",
      "accrued-at": 1511169724531,
      "interest-amount": "0.000200000000000000",
      "symbol": "ethbtc",
      "currency": "btc",
      "id": 394,
      "state": "accrual",
      "account-id": 17747,
      "user-id": 119913,
      "created-at": 1511169724531
    }
  ]
}
</code></pre>


<a id="v1_margin_accounts_balance"> GET /v1/margin/accounts/balance 대차 계정 상세정보 </a>
--------------------------------------------------

요청 Parameter

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
symbol            | false      | string  | 거래 페어를 get Parameter로 합니다.                       |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
symbol            | true       | string  | 거래 페어                                                    | 
state             | true       | string  | 계정 상태                                                    | working,fl-sys,fl-mgt,fl-end
risk-rate         | true       | object  | 리스크 율                                                    | 
fl-price          | true       | string  | 강제 청산 가격                                               | 
list              | true       | array   | 하위 계정 리스트                                             | 


Response 예시:
<pre><code>
/* GET /v1/margin/accounts/balance?symbol=btcusdt

*/
{
    "status": "ok",
    "data": [
        {
            "id": 18264,
            "type": "margin",
            "state": "working",
            "symbol": "btcusdt",
            "fl-price": "0",
            "fl-type": "safe",
            "risk-rate": "475.952571086994250554",
            "list": [
                {
                    "currency": "btc",
                    "type": "trade",
                    "balance": "1168.533000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "frozen",
                    "balance": "0.000000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "loan",
                    "balance": "-2.433000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "interest",
                    "balance": "-0.000533000000000000"
                },
                {
                    "currency": "usdt",
                    "type": "trade",//대차 계정 사용 가능
                    "balance": "1313.534000000000000000"
                },
                {
                    "currency": "usdt",
                    "type": "frozen",//대차 계정 동결
                    "balance": "0.000000000000000000"
                },
                {
                    "currency": "usdt",
                    "type": "loan",//대차 완료
                    "balance": "-140.234099999999999920"
                },
                {
                    "currency": "usdt",
                    "type": "interest",//usdt반환 대기 이자
                    "balance": "-0.931206660000000000"
                },
                {
                    "currency": "btc",
                    "type": "transfer-out-available",//btc 전환 가능
                    "balance": "1163.872174670000000000"
                },
                { "currency": "usdt",
                    "type": "transfer-out-available",//usdt 전환 가능
                    "balance": "1313.534000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "loan-available",//btc 대출 가능
                    "balance": "8161.876538350676000000"
                },
                {
                    "currency": "usdt",
                    "type": "loan-available",//usdt 대출 가능
                    "balance": "49859.765900000000000080"
                }
            ]
        }
    ]
}
</code></pre>


가상 화폐 출금 API
===================

[Global(Pro)출금 주소 리스트에 있는 출금 주소]로만 출금이 지원됩니다.

<a id="v1_dw_withdraw_api_create"> POST /v1/dw/withdraw/api/create 가상화폐 출금 신청 </a>
---------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
address           | true       | string  | 출금 주소                                                 |          | 
amount            | true       | string  | 출금 수량                                                 |          | 
currency          | true       | string  | 자산 유형                                                 |          | btc, ltc, bch, eth, etc(후오비 글로벌에서 지원하는 모든 코인)
fee               | false      | string  | 이체 수수료                                               |          | 
addr-tag          | false      | string  | 가상화폐 쉐어 주소 tag는 xrp，xem，bts，steem，eos，xmr에 사용됨 |   | 형식, "123" 류의 정수 기호


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | false      | long    | 출금 ID                                                      | 


Response 예시:

<pre><code>
/* POST /v1/dw/withdraw/api/create*/
{
  "address": "0xde709f2102306220921060314715629080e2fb77",
  "amount": "0.05",
  "currency": "eth",
  "fee": "0.01"
}
{
  "status": "ok",
  "data": 700
}
</code></pre>


<a id="v1_dw_withdrawvirtual_withdrawid_cancel"> POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel 가상화폐 출금 신청 취소하기 </a>
------------------------------------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
withdraw-id       | true       | long    | 출금ID는 path에 기입해 주시기 바랍니다.                   |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
data              | false      | long    | 출금 ID                                                      | 


Response 예시:

<pre><code>
/* POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel */
{
  "status": "ok",
  "data": 700
}
</code></pre>


<a id="v1_query_depositwithdraw"> GET /v1/query/deposit-withdraw 가상화폐 입출금 내역 조회 </a>
---------------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
currency          | true       | string  | 코인 종류                                                 |          | 
type              | true       | string  | 'deposit' or 'withdraw'                                   |          | 
from              | false      | string  | 조회 개시 ID                                              |          | 
size              | false      | string  | 내역 크기 조회                                            |          | 


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
id                | true       | long    |                                                              | 
type              | true       | long    | 유형                                                         | 'deposit' 'withdraw'
currency          | true       | string  | 코인 종류                                                    | 
tx-hash           | true       | string  | Hash 거래                                                    | 
amount            | true       | long    | 개수                                                         | 
address           | true       | string  | 주소                                                         | 
address-tag       | true       | string  | 주소 태그                                                    | 
fee               | true       | long    | 수수료                                                       | 
state             | true       | string  | 상태                                                         | 하단 표 참조
created-at        | true       | long    | 개시 시간                                                    | 
updated-at        | true       | long    | 마지막 업데이트 시간                                         | 


* 가상화폐 출금 상태 정의:

상태             | 설명
-----------------|--------------
submitted        | 제출 완료
reexamine        | 심사 중
canceled         | 철회 완료
pass             | 심사 통과
reject           | 심사 거절
pre-transfer     | 처리 중
wallet-transfer  | 이체 완료
wallet-reject    | 지갑 거절
confirmed        | 블록 확인 완료
confirm-error    | 블록 확인 오류
repealed         | 철회 완료


* 가상화폐 입금 상태 정의: 

상태             | 설명
-----------------|--------------
unknown          | 상태 미정
confirming       | 확인 중
confirmed        | 확인 중
safe             | 완료
orphan           | 확인 대기 중


Response 예시:

<pre><code>
/* GET /v1/query/deposit-withdraw?currency=xrp&type=deposit&from=5&size=12 */

{
    
    "status": "ok",
    "data": [
      {
        "id": 1171,
        "type": "deposit",
        "currency": "xrp",
        "tx-hash": "ed03094b84eafbe4bc16e7ef766ee959885ee5bcb265872baaa9c64e1cf86c2b",
        "amount": 7.457467,
        "address": "rae93V8d2mdoUQHwBDBdM4NHCMehRJAsbm",
        "address-tag": "100040",
        "fee": 0,
        "state": "safe",
        "created-at": 1510912472199,
        "updated-at": 1511145876575
      },
     ...
    ]
}
</code></pre>


ETF 인터페이스 추가하기
=======================

* 변경 배경

ETF의 시장 가격과 그 구성 자산의 가치 편차는 시장 참여자에게 차익 거래 기회를 제공합니다. 이에 따라 HB10 ETF 거래를 지속한 후, ETF의 스왑 인/ 스왑 아웃이 개시될 예정입니다. 본 변경의 주요 목적은 사용자에게 ETF의 스왑 인/아웃에 참여할 수 있는 인터페이스를 제공하는 것입니다. 

* 변경 내용

Method | API                                                                 | Description
-------|---------------------------------------------------------------------|-------------
GET    | [/etf/swap/config](#etf_swap_config)                                | 새로운 인터페이스. 사용자는 본 인터페이스를 통해 ETF 스왑 인/아웃의 기본 정보(단일 스왑 인 최소/최대 수량, 단일 스왑 아웃 최소/최대 수량, 스왑 인/아웃 요율, 최신 ETF 스왑 인/아웃 상태 및 EFT 구성 구조 등)를 얻을 수 있음.
POST   | [/etf/swap/in](#etf_swap_in)                                        | 새로운 인터페이스. 사용자는 본 인터페이스를 통해 일정 수량의 ETF를 스왑 인 할 수 있음.
POST   | [/etf/swap/out](#etf_swap_out)                                      | 새로운 인터페이스. 사용자는 본 인터페이스를 통해 일정 수량의 ETG에 상응하는 코인을 스왑 아웃할 수 있음. 
GET    | [/etf/swap/list](#etf_swap_list)                                    | 새로운 인터페이스. 사용자는 본 인터페이스를 통해 ETF 스왑 인/아웃 상세 내역을 얻을 수 있음. 최대 100개까지 지원.
GET    | [/quotation/market/history/kline](#quotation_market_history_kline)  | 기존 인터페이스. Symbol이 hb10일 경우, 사용자는 hb10ETF 순가치의 Kline(open, high, low, close, amount, vol 등)을 얻을 수 있음. 순가치 정보이므로 the amount와 vol은 0으로 돌아갈 수 있음. HB10 ETF의 순 가치는 매 15초 마다 한 번씩 계산됨.


구체적인 인터페이스 내용
-------------------------

<a id="etf_swap_config"> GET /etf/swap/config </a>
---------------------

* 요청 Parameter

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
etf_name               | True     | String      | -     | Etf 기금 명칭                | hb10


* Response 결과

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
purchase_min_amount    | True     | Int         | -     | 단일 최소 스왑 인 수량       | 
purchase_max_amount    | False    | Int         | -     | 단일최대 스왑 아웃 수량      | 
redemption_min_amount  | True     | Int         | -     | 단일 최소 스왑 아웃 수량     | 
redemption_max_amount  | False    | Int         | -     | 단일 최대 스왑 아웃 수량     | 
purchase_fee_rate      | True     | double      | (5,4) | 스왑 인 요율                 | 
redemption_fee_rate    | True     | double      | (5,4) | 스왑 아웃 요율               | 
etf_status             | True     | Int         | -     | 스왑 인/아웃 상태            | 상태: (정상)-1, (리밸런싱으로 인한 스왑 인/아웃 일시 중단) -2, (기타 요인으로 인한 스왑 인/아웃 일시 중단) -3, (스왑 인 일시 중단) -4, (스왑 아웃 일시 중단) -5
unit_price             | True     | Array       | -     | ETF 구성 정보로서, 구성 코인 코드와 대응되는 수량 포함 | 리밸런싱은 구성 정보에 변화를 야기할 수 있음 


unit_price

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         
-----------------------|----------|-------------|-------|------------------------------
currency               | True     | String      | -     | 구성 코인 종류
amount                 | True     | Double      | -     | 구성 코인 수량


Response 예시: 
<pre><code>
{
  "code": 200,
  "data": {
    "purchase_min_amount": 10000,
    "purchase_max_amount": 100000,
    "redemption_min_amount": 10000,
    "redemption_max_amount": 10000,
    "purchase_fee_rate": 0.001,
    "redemption_fee_rate": 0.002,
    "etf_status":1
    "unit_price": [
      {
        "currency": "eth",
        "amount": 19.9
      },
      {
        "currency": "btc",
        "amount": 9.9
      }
    ]
  },
  "message": null,
  "success": true
}
</code></pre>


<a id="etf_swap_in"> POST /etf/swap/in </a>
-----------------
<a id="etf_swap_out "> POST /etf/swap/out </a>
------------------

* 요청 Parameter

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
etf_name               | True     | String      | -     | Etf 기금 명칭                | hb10
amount                 | True     | Int         | -     | 스왑 인 수량 (POST /etf/swap/in) 또는 스왑 아웃 수량 (POST /etf/swap/out)  | 스왑 인/아웃 수량의 범위는 Parameter 인터페이스 GET /etf/swap/config에서 제공하는 상응하는 범위 참조


* Response 결과

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
code                   | True     | Int         | -     | 결과 반환 코드               | 반환 코드 해석 표 참조
data                   | True     |             | -     |                              | 
message                | True     |             | -     |                              | 
success                | True     | Boolean     | -     | 요청 성공 여부               | Ture or false


* 요청 예시:

<pre><code>
{
    "code": 200,
    "data": null,
    "message": null,
    "success": true
}
</code></pre>

*반환 코드 해석 표

반환 코드  | 설명
-----------|---------------
200        | 정상
10404      | 기금 코드가 부정확하거나 존재하지 않음
13403      | 계정 잔액 부족
13404      | 기금 조정 중에는 스왑 인/아웃이 불가능 함
13405      | 설정된 항목에 문제가 발생하여 기금 스왑 인/아웃이 불가능 함
13406      | 비 API 조정으로 요청이 거절됨
13410      | API 서명 오류
13500      | 시스템 오류
13601      | 리밸런싱 기간: 스왑 인/아웃 일시중단
13603      | 기타 요인으로 스왑 인/아웃 일시중단
13604      | 스왑 인 일시중단
13605      | 스왑 아웃 일시중단
13606      | 스왑 인 또는 스왑 아웃의 기금 지분이 규정 범위를 초과함

<a id="etf_list"> GET /etf/list </a>
--------------

* 요청 데이터

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
etf_name               | True     | String      | -     | Etf 기금 명칭                | hb10
offset                 | True     | Int         | -     | Response 시작 포인트         | &gt;=0. 예, offset=0일 경우, 최근 기록부터 시작된다는 의미
limit                  | True     | Int         | -     | 최대 반환 내역 수            | &gt;0 그리고 &lt;=100


* 요청 결과

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
id                     | True     | Long        | -     | 작업 ID                      | 
gmt_created            | True     | Long        | -     | 작업 시간(밀리 세컨드)       | 
currency               | True     | String      | -     | 기금 명칭                    | 
amount                 | True     | Double      | -     | 기금 수량                    | 
type                   | True     | Int         | -     | 작업 유형                    | 스왑 인-1, 스왑 아웃-2
status                 | True     | Int         | -     | 작업 결과 상태               | 성공-2
detail                 | True     | Detail[]    | -     | 상세정보                     | 


Detail

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         
-----------------------|----------|-------------|-------|------------------------------
used_ currency_list    | Ture     | Currency[]  | -     | 스왑 아웃 자산 리스트. 스왑 인일 경우, 본 Parameter는 스왑 인에 사용된 구성 코인의 상세정보를 포함. 스왑 아웃일 경우, 본 Parameter는 스왑 아웃의 기금 상세정보를 포함.
rate                   | Ture     | double      | -     | 요율
fee                    | Ture     | double      | -     | 실제 받은 수수료
point_card_amount      | Ture     | double      | -     | 수수료 쿠폰으로 할인된 수수료
obtain_ currency_list  | Ture     | Currency[]  | -     | 변경된 자산 리스트. 스왑 인일 경우, 본 Parameter는 스왑 아웃에 사용된 기금 상세정보를 포함. 스왑 아웃일 경우, 본 Parameter는 스왑 인에 사용된 구성 코인 상세정보를 포함.

Currency

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         
-----------------------|----------|-------------|-------|------------------------------
currency               | True     | String      | -     | 구성 코인 명칭 또는 기금 명칭
amount                 | True     | Double      | -     | 수량


* Response 예시:

<pre><code>
{
  "code": 200,
  "data": [
    {
      "id": 112222,
      "gmt_created": 1528855872323,
      "currency": "hb10",
      "amount": 11.5,
      "type": 1,
      "status": 2,
      "detail": {
        "used_ currency_list": [
          {
            "currency": "btc",
            "amount": 0.666
          },
          {
            "currency": "eth",
            "amount": 0.666
          }
        ],
        "rate": 0.002,
        "fee": 100.11,
        "point_card_amount":1.0,
        "obtain_ currency_list": [
          {
            "currency": "hb10",
            "amount": 1000
          }
        ]
      }
    },
    {
      "id": 112223,
      "gmt_created": 1528855872323,
      "currency": "hb10",
      "amount": 11.5,
      "type": 2,
      "status": 1,
      "detail": {
        "used_ currency_list": [
          {
            "currency": "btc",
            "amount": 0.666
          },
          {
            "currency": "eth",
            "amount": 0.666
          }
        ],
        "rate": 0.002,
        "fee": 100.11,
        "point_card_amount":1.0,
        "obtain_ currency_list": [
          {
            "currency": "hb10",
            "amount": 1000
          }
        ]
      }
    }
  ],
  "message": null,
  "success": true
}
</code></pre>


<a id="quotation_market_history_kline"> GET /quotation/market/history/kline ETF순 가치 얻기 </a>
----------------------------------------------------

요청 Parameter:

Parameter명칭     | 필수여부   | 유형    | 설명                                                      |  기본값  | 값의 범위
------------------|------------|---------|-----------------------------------------------------------|----------|--------------------
symbol            | true       | string  | ETF명칭                                                   |          | hb10
period            | true       | string  | Kline유형                                                 |          | 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1year
limit             | false      | integer | 수량 얻기                                                 |          | [1,2000]


Response 데이터:

Parameter명칭     | 필수여부   | 유형    | 설명                                                         | 값의 범위           
------------------|------------|---------|--------------------------------------------------------------|---------------------
status            | true       | string  | 요청 처리 결과                                               | "ok" , "error"
ts                | true       | number  | 요청 생성 시점, 단위: 밀리 세컨드                            | 
tick              | true       | object  | KLine 데이터                                                 | 
ch                | true       | string  | 데이터 소속의 channel，형식: market.$symbol.kline.$period    | 


data 설명: 

<pre><code>
"data": [
{
    "id": Kline id,
    "amount": 체결 량(순 가치=0),
    "open": 시가,
    "close": 종가, Kline이 가장 늦은 시점이 최신 체결가가 됨
    "low": 최저가,
    "high": 최고가,
    "vol": 체결액 (순 가치=0）
  }
]
</code></pre>


Response 예시: 

<pre><code>
{
  "code": 200,
  "success": "True",
  "data": [
{
    "id": 1499184000,
    "amount": 0,
    "open": 0.7694,
    "close": 0.769,
    "low": 0.769,
    "high": 0.7694,
    "vol": 0
  },
...
]
}
</code></pre>


모계정/하위계정 인터페이스 새로 추가하기
=========================================

<a id="v1_subuser_transfer"> POST /v1/subuser/transfer 모계정과 하위계정 간 이체 실행하기 </a>
------------------------------------------------------------

* 요청 Parameter

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
sub-uid                | True     | Long        | -     | 하위계정 uid                 | -
currency               | True     | String      | -     | 코인 종류                    | -
amount                 | True     | Decimal     | -     | 이체 금액                    | -
type                   | True     | String      | -     | 이체 유형                    | master-transfer-in（하위계정에서 모계정으로 가상화폐 이체）/master-transfer-out （모계정에서 하위계정으로 가상화폐 이체）/master-point-transfer-in （하위계정에서 모계정으로 수수료 쿠폰 이체）/master-point-transfer-out（모계정에서 하위계정으로 수수료 쿠폰 이체）


* Response 결과

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
data                   | True     | Int         | -     | 이체 주문 id                 | -
status                 | True     |             | -     | 상태                         | "OK" or "Error"


* Response 예시:

<pre><code>
{
 “data”:123456,
 “status”:”ok”
}
</code></pre>


* Response 코드

error_code                                           | 설명                                                             | 유형
-----------------------------------------------------|------------------------------------------------------------------|-------------
account-transfer-balance-insufficient-error          | 계정 잔액 부족                                                   | String
base-operation-forbidden                             | 작업 금지(모계정과 하위계정 관계에 오류가 있을 시 보고)          | String


<a id="v1_subuser_aggregatebalance"> GET /v1/subuser/aggregate-balance 모계정에서 모든 하위 계정 각 코인 별 잔액 합계 조회하기 </a>
-----------------------------------------------------------------------------------------

* 요청 Parameter

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
요청 Parameter 없음    |          |             |       |                              | 


* Response 결과

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
status                 | True     |             | -     | 상태                         | "OK" or "Error"
data                   | True     | list        | -     |                              | -


data

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
currency               | Y        | String      | -     | 하위 계정 코인 명            | -
balance                | Y        | String      | -     | 하위 계정의 해당 코인 모든 잔액 (가용 잔액 및 동결 잔액의 총 합)  | -


* Response 예시

<pre><code>
{
  "status": "ok",
  "data": [
      {
        "currency": "eos",
        "balance": "1954559.809500000000000000"
      },
      {
        "currency": "btc",
        "balance": "0.000000000000000000"
      },
      {
        "currency": "usdt",
        "balance": "2925209.411300000000000000"
      },
      ...
   ]
}
</code></pre>

<a id="v1_account_accounts/subuid"> GET /v1/account/accounts/{sub-uid} 모계정에서 하위 계정의 각 코인 별 계정 잔액 조회하기 </a>
----------------------------------------------------------------------------------------

* 요청 Parameter

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
sub-uid                | True     | Long        | -     | 하위 계정의 UID              | -


* Response 결과

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
id                     | -        | Long        | -     | 하위 계정 ID                 | -
type                   | -        | String      | -     | 계정 유형                    | Spot: 현물계정, point: 수수료쿠폰 계정
list                   | -        | Object      | -     | -                            | -


List 설명

Parameter              | 필수여부 | 데이터 유형 | 길이  | 설명                         | 값의 범위
-----------------------|----------|-------------|-------|------------------------------|-------------
currency               | -        | String      | -     | 코인                         | -
type                   | -        | String      | -     | 계정 유형                    | Trade: 거래 계정, frozen: 동결 계정
balance                | -        | Decimal     | -     | 계정 잔액                    | -


* Response 예시:

<pre><code>
{
       "status": "ok",
	"data": [
	{
	   "id": 9910049,
	   "type": "spot",
	   "list": [
             {
	       "currency": "btc",
	        "type": "trade",
	        "balance": "1.00"
	     },
	     {
	       "currency": "eth",
	       "type": "trade",
	       "balance": "1934.00"
	     }
	     ]
	},
	{
	"id": 9910050,
	"type": "point",
	"list": []
	}
	]
}
</code></pre>

