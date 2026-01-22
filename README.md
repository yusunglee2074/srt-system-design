# SRT 예매 시스템

추석 예매와 같이 인기 있는 노선이 매일 존재하는 SRT의 예매 시스템을 설계합니다.

## 1. 요구사항 정의

### 기능적 요구사항
- 특정 날짜, 시간, 노선 조회
- 특정 날짜, 시간, 노선 예매
- 특정 날짜와 시간대의 노선은 특성 시간에 오픈합니다.

### 비 기능적 요구사항
- 노선 예매에는 높은 일관성, 노선 조회에는 가용성을 우선합니다.
- read >> write
- 명절예매 같은 튀는 트래픽을 감당할 확장 가능설계

### 고려하지 않는 것
- PG 결제 일관성
- 경유, 복합 경로(입석 + 좌석), 좌석 등급

## 2. 데이터 모델링 및 API 설계

### 핵심 엔티티
- Schedule(특정 날짜, 시간, 노선 스케쥴)
- Seat(좌석)
- Booking(예매)
- Train(기차)
- Stataion(역)
- ScheduleBase(스케쥴 템플릿)

### 핵심 API
- GET /schedules?date={date}&depart_station={depart_station}&arrive_station={arrive_station} -> Partial<Schedule>[] (+매진여부)
- GET /schedules/{id} -> Schedule
- GET /schedules/{id}/seats -> Seat[]
- POST /bookings/lock -> Booking
header: JWT
body: {
    seat_id
}
- POST /bookings/confirm -> Booking
body: {
    seat_id,
    pg_confirm_key 
}
- DELETE /bookings/{id} (예매 취소)


## 3. 상세 설계
![Final Answer](public/srt-answer.png)
### Schedule과 Seat은 언제 만들어지는가
2개월 후의 것들을 Cron을 통해 만들어 집니다.


