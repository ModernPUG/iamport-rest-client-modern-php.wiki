## API 종류
### authenticate : REST API사용을 위한 인증(access_token취득)
- POS /users/getToken

### payments : 결제내역 조회 및 결제 취소
- GET /payments/{imp_uid}
- GET /payments/find/{merchant_uid}
- GET /payments/status/{payment_status}
- POST /payments/cancel

### payments.validation : payments확장기능. 결제될 내역에 대한 사전정보 등록&검증
- POST /payments/prepare
- GET /payments/prepare/{merchant_uid}

### subscribe : ActiveX없는 간편결제, 정기 예약 결제 기능
- POST /subscribe/payments/onetime
- POST /subscribe/payments/again
- POST /subscribe/payments/schedule
- POST /subscribe/payments/unschedule

### subscribe.customer : subscribe확장기능. 구매자 빌키 관리
- DELETE /subscribe/customers/{customer_uid}
- GET /subscribe/customers/{customer_uid}
- POST /subscribe/customers/{customer_uid}