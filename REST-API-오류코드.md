# REST API 오류코드

### 시세 API 오류 코드

오류 코드                 |   설명
--------------------------|-------------
bad-request               | 요청 오류
invalid-parameter         | Parameter 오류
invalid-command           | 명령어 오류

* code의 구체적인 해석은 해당 err-msg를 참조해 주시기 바랍니다.

### 거래 API 오류 코드

오류 코드                                        |   설명
-------------------------------------------------|-------------
base-symbol-error                                | 존재하지 않는 거래 페어
base-currency-error                              | 존재하지 않는 코인
base-date-error                                  | 날짜 형식 오류
account-transfer-balance-insufficient-error      | 잔액 부족으로, 동결 불가능
bad-argument                                     | 유효하지 않은 Parameter
api-signature-not-valid                          | API 서명 오류
gateway-internal-error                           | 시스템 처리량이 많으므로 잠시 후 다시 시도해 주세요
security-require-assets-password                 | 자금 비밀번호를 입력해 주세요
audit-failed                                     | 주문 실패
ad-ethereum-addresss                             | 유효한 ETH 주소를 입력해 주세요
order-accountbalance-error                       | 계정 잔액 부족
order-limitorder-price-error                     | 지정가 주문 가격이 한도를 초과했습니다.
order-limitorder-amount-error                    | 지정가 주문 수량이 한도를 초과했습니다.
order-orderprice-precision-error                 | 주문 가격이 precision한도를 초과했습니다.
order-orderamount-precision-error                | 주문 수량이 precision 한도를 초과했습니다.
order-marketorder-amount-error                   | 주문 수량이 한도를 초과했습니다.
order-queryorder-invalid                         | 해당 주문 내역 조회가 불가능합니다.
order-orderstate-error                           | 주문 상태 오류
order-datelimit-error                            | 조회 가능 시간을 초과했습니다. 
order-update-error                               | 주문 업데이트 오류
