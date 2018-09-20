# WebSocket API 오류코드

정보에 오류가 있을 경우 회신 되는 형식
<pre><code>
{
  "id": "id generate by client",
  "status": "error",
  "err-code": "err-code",
  "err-msg": "err-message",
  "ts": 1487152091345
}
</code></pre>

주석: “ts”는 오류 정보 생성의 타임 스탬프이며, 단위는 밀리 세컨드입니다.

err-msg                                                 | 설명
--------------------------------------------------------|-------
invalid topic market.invalidsymbol.kline.1min           | Symbol 오류
invalid topic market.btccny.kline.3min                  | Topic 오류
unsub with not subbed topic market.btccny.trade.detail  | 미 구독 topic의 구독 취소
unsub with not subbed topic not-exists-topic            | 존재하지 않는 topic의 구독 취소
invalid topic market.invalidsymbol.trade.detail         | Symbol 오류
