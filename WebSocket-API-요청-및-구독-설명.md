# WebSocket API 요청 및 구독 설명

### 1. 접속 주소

- Huoi Pro시세 요청 주소: wss://api.huobi.pro/ws
- HADAX 시세 요청 주소: wss://api.hadax.com/ws

### 2. 데이터 압축

WebSocket API Response의 모든 데이터는 GZIP으로 압축되었습니다. Client는 데이터를 받은 후 압축을 해제해야 하며 pako 사용을 추천합니다.
- ( ‘pako’는 압축 및 압축 해제를 지원하는 GZIP library입니다. )


### 3. WebSocket library

‘ws’는 Node.js로 구성된 WebSocket library입니다.


### 4. Frequency

WebSocket API는 양방향 Frequency를 지원합니다. Server와 Client 모두 ping message 발송이 가능하며, 상대방 pong message에 회신이 가능합니다.

WebSocket Server Frequency 발송：
<pre><code>
{"ping": 18212558000}
</code></pre>

WebSocket Client는 다음과 같이 회신해야 합니다.
<pre><code>
{"pong": 18212558000}
</code></pre>

주석: 회신 데이터의‘pong’값은 수신한‘ping’값이어야 합니다. 주석：WebSocket Client 와WebSocket Server를 연결한 후, WebSocket Server는 WebSocket Client에 5초 간격으로(변동 가능) Frequency를 1회 발송합니다. WebSocket Client가 Frequency를 2회 무시할 경우, WebSocket Server는 능동적으로 연결을 끊게 됩니다.

WebSocket Client가 최근 발송한 2회의 Frequency message 중 1개가 ping 값일 경우, WebSocket Server는 모두 WebSocket 연결을 유지합니다.

<pre>
<nowiki>┌────────┐                         ┌────────┐      </nowiki>
<nowiki>│ Client │                         │ Server │      </nowiki>
<nowiki>└───┬────┘                         └───┬────┘      </nowiki>
<nowiki>    │            {"ping": 18212558000} │           </nowiki>
<nowiki>    │&lt;─────────────────────────────────┤           </nowiki> 
<nowiki>    │                                  │ wait 5s   </nowiki>
<nowiki>    │                                  ├───┐       </nowiki>
<nowiki>    │                                  │&lt;──┘       </nowiki>
<nowiki>    │            {"ping": 18212558000} │           </nowiki>
<nowiki>    │&lt;─────────────────────────────────┤           </nowiki>
<nowiki>    │                                  │           </nowiki>
<nowiki>    │ {"pong": 18212558000}            │           </nowiki>
<nowiki>    ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄&gt;│           </nowiki>
<nowiki>    │                                  │           </nowiki>
</pre>
<nowiki>
</nowiki>


주석: WebSocket Client가 Frequency를 2회 무시할 경우, WebSocket Server는 능동적으로 연결을 끊게 됩니다. 

WebSocket Client Frequency 발송:

<pre><code>
{"ping": 18212553000}
</code></pre>

주석: 발송한 message의 ‘ping’값은 반드시 Long 형식이어야 하며, 그렇지 않을 경우 오류 메시지가 회신 됩니다.

<pre><code>
{
  "ts": 1492420473027,
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid ping"
}
</code></pre>

WebSocket Server는 다음과 같이 회신할 것입니다.

<pre><code>
{"pong": 18212553000}
</code></pre>

주석: 회신 데이터의 ‘pong’값은 수신한’ping’값 그대로이어야 합니다.

오류 정보 회신 형식은 다음과 같습니다.

<pre><code>
{
"id": "id generate by client",
"status": "error",
"err-code": "err-code",
"err-msg": "err-message",
"ts": 1487152091345
}
</code></pre>

주석: ts는 오류 정보 생성의 타임 스탬프이며, 단위는 밀리 세컨드입니다.

### 5. Topic 형식

데이터 구독과 데이터 요청은 모두 다음과 같은 Topic 및 Topic의 어법을 사용해야 합니다.

Topic 유형    | Topic 어법                         | sub/req   | 설명
--------------|------------------------------------|-----------|-----
KLine         | market.$symbol.kline.$period       | sub/req   | K라인 데이터(단위 별 시간 구역의 시가, 종가, 고가, 저가, 거래량, 체결액, 체결 거래 수 등의 데이터 포함) $period 선택 가능 값: {1min, 5min, 15min, 30min, 60min, 4hour, 1day, 1mon, 1week, 1year}
Market Depth  | market.$symbol.depth.$type         | sub/req   | 거래 심도, 상이한 step에 취합된 매수1, 매수2, 매수3 등과 매도1, 매도2, 매도3 등의 데이터$type 선택 가능 값: {step0, step1, step2, step3, step4, step5, percent10} （합병 심도는 0-5）step0인 경우, 심도를 합병하지 않음
Trade Detail  | market.$symbol.trade.detail        | sub/req   | 거래 체결 내역, 체결 가격, 체결량, 체결 방향 등의 정보 포함
Market Detail | market.$symbol.detail              | sub/req   | 최근 24시간 체결량, 체결액, 시가, 종가, 최고가, 최저가, 체결 수 등의 정보 포함
Market Tickers| market.tickers                     | sub       | 대외적으로 공개되는 거래 페어의일별 K line, 최근 24시간 체결량 등의 정보

* $symbol 은 거래 페어를 의미하며, 선택 가능 값은 {ethbtc, ltcbtc, etcbtc, bchbtc......} 등이 있습니다.
* 사용자가 “심도 합병”을 선택할 경우, 일정 호가 정밀도 내의 시장 대기 주문만 합병하여 표시됩니다. 합병 심도는 표시 방식만 변경되는 것이며, 실제 체결 가격이 변경되는 것은 아닙니다.


### 6. 데이터 요청(req/rep)

데이터 요청의 데이터 회신은 1번만 가능합니다.

데이터 요청 형식

<pre><code>
{
  "req": "topic to req",
  "id": "id generate by client"
}
</code></pre>

* ‘req’ 값은 topic이며, ‘5. topic형식’의 topic 형식을 참조해 주시기 바랍니다.


정상적 데이터 요청 예시:

<pre><code>
{
  "req": "market.btcusdt.kline.1min",
  "id": "id10"
}
</code></pre>


데이터 회신 예시：

<pre><code>
{
  "status": "ok",
  "rep": "market.btcusdt.kline.1min",
  "tick": [
    {
      "amount": 1.6206,
      "count":  3,
      "id":     1494465840,
      "open":   9887.00,
      "close":  9885.00,
      "low":    9885.00,
      "high":   9887.00,
      "vol":    16021.632026
    },
    {
      "amount": 2.2124,
      "count":  6,
      "id":     1494465900,
      "open":   9885.00,
      "close":  9880.00,
      "low":    9880.00,
      "high":   9885.00,
      "vol":    21859.023500
    }
  ]
}
</code></pre>


잘못된 데이터 요청 예시:

<pre><code>
{
  "req": "market.invalidsymbo.kline.1min",
  "id": "id10"
}
</code></pre>



잘못된 정보의 회신 예시:

<pre><code>
{
  "status": "error",
  "id": "id10",
  "err-code": "bad-request",
  "err-msg": "invalid topic market.invalidsymbol.trade.detail",
  "ts": 1494483996521
}
</code></pre>


### 7. 데이터 구독(sub)

대략적인 데이터 구독(sub) 및 구독 데이터 접수 절차

<pre>
<nowiki>┌────────┐                         ┌────────┐ </nowiki> 
<nowiki>│ Client │                         │ Server │ </nowiki>
<nowiki>└───┬────┘                         └───┬────┘ </nowiki>
<nowiki>    │ {"sub": "topic"}                 │      </nowiki>
<nowiki>    ├─────────────────────────────────&gt;│      </nowiki>
<nowiki>    │                                  │      </nowiki>
<nowiki>    │              {"subbed": "topic"} │      </nowiki>
<nowiki>    │&lt;┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤      </nowiki>
<nowiki>    │                                  │      </nowiki>
<nowiki>    │        {"tick": "data of topic"} │      </nowiki>
<nowiki>    │&lt;┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤      </nowiki>
<nowiki>    │                                  │      </nowiki>
<nowiki>    │        {"tick": "data of topic"} │      </nowiki>
<nowiki>    │&lt;┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤      </nowiki>
<nowiki>    │                                  │      </nowiki>
</pre>

주석: topic 구독 성공 후, topic에 대응되는 데이터가 업데이트 되는 경우 Server에서 일정한 Frequency로 topic에 대응되는 데이터를 Client에게 발송해 줍니다.

데이터 구독 형식

WebSocket API와 성공적으로 연결한 후, Server로 다음과 같은 형식의 데이터를 발송하여 데이터를 구독합니다.

<pre><code>
{
  "id": "id generate by client",
  "sub": "topic to sub",
  "freq-ms": 1000
}
</code></pre>



주석: id parameter는 선택 가능합니다. 주석: freq-ms parameter는 선택 가능하며, 선택 가능 값은 {1000,&nbsp;2000,&nbsp;3000,&nbsp;4000,&nbsp;5000}입니다. freq-ms가 전송되지 않을 경우 기본적으로 0으로 설정되며, 새로운 데이터가 있을 경우 바로 Client에게 전송됩니다. freq-ms는 Server의 발송 Frequency를 결정합니다.


정상적 구독 예시:

<pre><code>
{
  "sub": "market.btcusdt.kline.1min",
  "id": "id1"
}
</code></pre>


* ‘sub’값은 topic이며, ‘5. topic형식’의 topic 형식을 참조해 주시기 바랍니다.

구독 성공 시, 회신 되는 데이터 예시:

<pre><code>
{
  "id": "id1",
  "status": "ok",
  "subbed": "market.btcusdt.kline.1min",
  "ts": 1489474081631
}</code></pre>


향후 K Line 업데이트가 있을 때 마다 client에서 데이터를 받게 됩니다. 예시：

<pre><code>
{
  "ch": "market.btcusdt.kline.1min",
  "ts": 1489474082831,
  "tick": {
    "id": 1489464480,
    "amount": 0.0,
    "count": 0,
    "open": 7962.62,
    "close": 7962.62,
    "low": 7962.62,
    "high": 7962.62,
    "vol": 0.0
  }
}
</code></pre>


tick 설명:

<pre><code>
"tick": {
    "id": KLineid,
    "amount": 체결량,
    "count": 체결 거래 수,
    "open": 시가,
    "close": 종가, Kline이 가장 늦은 시점의 최신 체결가
    "low": 최저가,
    "high": 최고가,
    "vol": 체결액, sum(매 체결가* 해당 거래 체결량)
  }
</code></pre>

구독 오류 예시:

구독 오류(symbol 오류):

<pre><code>
{
  "sub": "market.invalidsymbol.kline.1min",
  "id": "id2"
}
</code></pre>


구독에 실패할 경우 회신 되는 데이터 예시:

<pre><code>
{
  "id": "id2",
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid topic market.invalidsymbol.kline.1min",
  "ts": 1494301904959
}
</code></pre>



구독 오류(topic 오류):

<pre><code>
{
  "sub": "market.btcusdt.kline.3min",
  "id": "id3"
}
</code></pre>



구독에 실패할 경우 회신 되는 데이터 예시:

<pre><code>
{
  "id": "id3",
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid topic market.btcusdt.kline.3min",
  "ts": 1494310283622
}
</code></pre>

### 8. 구독 취소(unsub)

구독 취소 형식

WebSocket Client 데이터는 구독 후 취소가 가능하며, 구독을 취소한 경우 WebSocket Server는 해당 topic 데이터를 다시 발송하지 않습니다. 구독 취소 형식은 다음과 같습니다.

<pre><code>
{
  "unsub": "topic to unsub",
  "id": "id generate by client"
}
</code></pre>



정상적 구독 취소 예시

<pre><code>
{
  "unsub": "market.btcusdt.trade.detail",
  "id": "id4"
}
{
  "id": "id4",
  "status": "ok",
  "unsubbed": "market.btcusdt.trade.detail",
  "ts" 1494326028889
}
</code></pre>



잘못된 구독 취소 예시

잘못된 구독 취소 예시(미 구독한 topic을 취소한 경우):

<pre><code>
{
  "unsub": "market.btcusdt.trade.detail",
  "id": "id5"
}
</code></pre>


구독 취소에 오류가 있는 경우, 회신 되는 정보 예시:

<pre><code>
{
  "id": "id5",
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "unsub with not subbed topic market.btcusdt.trade.detail",
  "ts": 1494326217428
}
</code></pre>



구독 취소에 오류가 있는 경우 (존재하지 않는 topic을 구독 취소할 경우):

<pre><code>
{
  "unsub": "not-exists-topic",
  "id": "id5"
}</code></pre>



오류 메시지 회신 예시:

<pre><code>
{
  "id": "id5",
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "unsub with not subbed topic not-exists-topic",
  "ts": 1494326318809
}</code></pre>
