# 데이터 모델 (ERD 초안)

MVP 화면 흐름(`docs/screen-flow.md`)에 필요한 데이터를 테이블로 나눈다. 칸 이름과 타입은 1단계에서 Drizzle 스키마를 쓸 때 확정한다.

## 관계

```mermaid
erDiagram
    users ||--o{ records : "쓴다"
    records ||--o{ question_generations : "문제 생성 요청"
    question_generations ||--o{ questions : "만든 문제"
    records ||--o{ quiz_attempts : "퀴즈를 푼다"
    quiz_attempts ||--o{ answers : "출제·고른 답"
    questions ||--o{ answers : "어느 문제의 답"

    users {
        id id PK
        string email
        string password_hash
        datetime created_at
    }
    records {
        id id PK
        id user_id FK
        string title
        text content
        int review_count
        date next_review_at
        datetime created_at
        datetime updated_at
    }
    question_generations {
        id id PK
        id record_id FK
        string status "생성 중 / 완료 / 실패"
        datetime created_at
    }
    questions {
        id id PK
        id generation_id FK
        text prompt
        json choices "보기 4개"
        int correct_index
        text explanation "정답 내용"
    }
    quiz_attempts {
        id id PK
        id record_id FK
        datetime started_at
        datetime submitted_at "비어 있으면 푸는 중"
    }
    answers {
        id id PK
        id attempt_id FK
        id question_id FK
        int selected_index "비어 있으면 아직 안 고름"
        bool is_correct "채점 때 채움"
    }
```

## 테이블

| 테이블 | 행 하나 | 쓰는 화면 |
|---|---|---|
| users | 사용자 1명 | 로그인, 회원가입 |
| records | 기록 1개 | 홈, 기록 목록·상세·작성 |
| question_generations | AI 문제 생성 요청 1번 | 기록 상세, 퀴즈 시작 (생성 중·실패), 하루 한도 |
| questions | 문제 1개 | 퀴즈, 채점 결과 |
| quiz_attempts | 퀴즈 1번 | 퀴즈 이어 풀기, 채점 결과 |
| answers | 회차 안의 문제 1개와 고른 답 | 퀴즈, 채점 결과 |

## 화면 → 데이터

- 홈 "오늘 복습할 목록": 내 records 중 `next_review_at`이 오늘 이전인 것
- 퀴즈 시작 상태: 그 기록의 가장 최근 question_generations의 status (생성 중 / 완료 / 실패)
- 하루 생성 한도: 내 기록들의 오늘 question_generations 행 수
- 퀴즈 시작: 가장 최근 완료된 생성의 questions 10개 중 5개를 골라, 답이 빈 answers 5행을 만든다
- 이어 풀기: 그 기록의 quiz_attempts 중 `submitted_at`이 빈 것. 고른 답은 answers에 남아 있다
- 채점: 제출할 때 answers의 `is_correct`를 채우고 `submitted_at`을 적는다. records의 `review_count`, `next_review_at`을 갱신한다

## 결정

- 같은 기록을 여러 번 풀어도 매번 고른 답을 남긴다. 퀴즈 한 번을 quiz_attempts 한 행으로 두고, 답은 answers에 회차별로 쌓는다
- 저장할 때 문제를 10개 만들고, 퀴즈마다 5개를 골라 낸다. 출제된 5문제는 퀴즈 시작 때 만든 answers 5행이 기억한다
- 기록을 수정해도 문제를 자동으로 다시 만들지 않는다. 사용자가 "문제 다시 만들기"를 누르면 새 생성 요청을 만들고, 하루 한도에 포함한다
- 다시 만들어도 옛 문제는 지우지 않는다. 지난 answers가 옛 문제를 가리키기 때문이다. 퀴즈에는 가장 최근 완료된 생성의 문제만 쓴다
- 복습 간격(1일, 3일, 7일...)을 어떻게 늘릴지는 정하지 않았다. 채점 때 `review_count`와 `next_review_at`을 갱신한다는 것만 정한다
