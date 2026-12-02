# 동네 배달앱 · 데이터베이스 설계 팀 프로젝트

고객의 주문과 결제부터 점주의 조리, 라이더의 배달, 음식점 정산까지 이어지는 배달앱을 설계한 팀 프로젝트입니다. 소스와 실행 안내는 아래 작업 브랜치에서 확인할 수 있습니다.

| 구성 | 기술 | 코드 및 실행 안내 |
| --- | --- | --- |
| 데이터베이스 | MySQL 8 | [DB 브랜치](https://github.com/moonsun01/db-food-delivery/tree/db) · [설치 및 시연 데이터](https://github.com/moonsun01/db-food-delivery/blob/db/db/README.md) |
| 프론트엔드 | Next.js, TypeScript, Tailwind CSS, MSW | [프론트엔드 브랜치와 실행 안내](https://github.com/moonsun01/db-food-delivery/tree/front) |
| 백엔드 | Node.js, Express, MySQL | [백엔드 브랜치](https://github.com/moonsun01/db-food-delivery/tree/backend) · [실행 안내](https://github.com/moonsun01/db-food-delivery/blob/backend/backend/README.md) · [API 명세](https://github.com/moonsun01/db-food-delivery/blob/backend/backend/docs/api.md) |

## 데이터 모델

- 고객, 배송지, 주문·주문상세, 점주, 음식점·메뉴, 라이더, 배달·배달상태이력, 결제, 정산·정산상세까지 13개 테이블을 설계했습니다.
- 주문 정보와 결제 정보를 같은 처리 단위로 관리하고, 배달 상태 변화는 별도 이력 테이블에 저장하도록 설계했습니다.
- DB 브랜치에 [테이블 생성 SQL](https://github.com/moonsun01/db-food-delivery/blob/db/db/schema.sql)과 [시연용 데이터 SQL](https://github.com/moonsun01/db-food-delivery/blob/db/db/data.sql)이 있습니다. 테이블 생성 SQL은 같은 이름의 기존 실습 DB를 재생성하므로, 새 테스트 환경에서 실행하세요.

프론트엔드 브랜치는 MSW를 사용한 화면 시연을 지원합니다. 백엔드 브랜치는 JSON 모드와 MySQL 연결 방법을 각각 안내합니다.
