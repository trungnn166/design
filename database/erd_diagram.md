# ER図 / Entity Relationship Diagram

## トラベルアドバイザーシステム ERD

### Mermaid ER Diagram

```mermaid
erDiagram
    accounts ||--o| advisors : "has"
    accounts ||--o| advisor_success : "has"
    advisor_success ||--o{ advisors : "manages"
    advisors ||--o{ cases : "assigned to"
    advisors ||--o{ proposals : "creates"
    advisors ||--o{ portfolio_items : "owns"
    advisors ||--|| bank_information : "has"

    customers ||--o{ cases : "has"
    cases ||--o{ proposals : "has"
    cases ||--o{ case_tags : "tagged with"
    cases ||--o{ case_notes : "has"
    cases ||--o| form_responses : "related to"

    proposals ||--o{ proposal_accommodations : "includes"
    proposals ||--o{ proposal_activities : "includes"
    accommodations ||--o{ proposal_accommodations : "used in"
    accommodations ||--o{ accommodation_amenities : "has"
    amenities ||--o{ accommodation_amenities : "provided by"

    activities ||--o{ proposal_activities : "used in"

    forms ||--o{ form_questions : "contains"
    forms ||--o{ form_responses : "receives"
    form_responses ||--o{ form_answers : "contains"
    form_questions ||--o{ form_answers : "answered in"

    accounts {
        varchar id PK
        varchar user_id UK
        varchar password_hash
        enum role
        enum status
        datetime last_login_at
        datetime created_at
        datetime updated_at
    }

    advisors {
        varchar id PK
        varchar account_id FK
        varchar advisor_success_id FK
        varchar name
        varchar name_kana
        varchar email UK
        varchar phone
        json specialties
        text self_pr
        decimal cashback_rate
        int total_cases
        date joined_at
        enum status
    }

    advisor_success {
        varchar id PK
        varchar account_id FK
        varchar name
        varchar email UK
        varchar phone
        varchar department
        int managed_advisors_count
        enum status
    }

    customers {
        varchar id PK
        varchar name
        varchar name_kana
        varchar email UK
        varchar phone
        date birth_date
        text address
        int total_cases
        decimal total_spent
        enum status
        datetime registered_at
    }

    cases {
        varchar id PK
        varchar customer_id FK
        varchar assigned_advisor_id FK
        varchar destination
        date travel_start_date
        date travel_end_date
        int guests_count
        decimal budget
        enum status
        enum priority
        text notes
        boolean zoom_availability
        date zoom_date
    }

    case_tags {
        bigint id PK
        varchar case_id FK
        varchar tag_name
    }

    case_notes {
        bigint id PK
        varchar case_id FK
        varchar author_id FK
        enum note_type
        text content
        datetime created_at
    }

    proposals {
        varchar id PK
        varchar case_id FK
        varchar advisor_id FK
        varchar title
        text description
        varchar destination
        int guests_count
        decimal total_budget
        enum status
        json itinerary
        datetime submitted_at
    }

    accommodations {
        varchar id PK
        varchar name
        enum type
        varchar location
        varchar region
        int stars
        decimal rating
        int review_count
        decimal price_per_night
        text description
        boolean available
    }

    proposal_accommodations {
        bigint id PK
        varchar proposal_id FK
        varchar accommodation_id FK
        date check_in_date
        date check_out_date
        int nights
        int rooms
        decimal price
        int display_order
    }

    amenities {
        varchar id PK
        varchar name
        varchar name_en
        varchar category
        varchar icon
    }

    accommodation_amenities {
        bigint id PK
        varchar accommodation_id FK
        varchar amenity_id FK
    }

    activities {
        varchar id PK
        varchar name
        varchar category
        varchar location
        text description
        decimal price
        boolean available
    }

    proposal_activities {
        bigint id PK
        varchar proposal_id FK
        varchar activity_id FK
        date scheduled_date
        time scheduled_time
        int participants
        decimal price
        int display_order
    }

    forms {
        varchar id PK
        varchar name
        enum type
        text description
        enum status
        boolean is_editable
        int submissions_count
    }

    form_questions {
        bigint id PK
        varchar form_id FK
        text question_text
        enum question_type
        boolean is_required
        json options
        int display_order
    }

    form_responses {
        varchar id PK
        varchar form_id FK
        varchar case_id FK
        varchar customer_id FK
        varchar respondent_name
        varchar respondent_email
        datetime submitted_at
    }

    form_answers {
        bigint id PK
        varchar response_id FK
        bigint question_id FK
        text answer_text
        decimal answer_number
        date answer_date
        json answer_json
    }

    portfolio_items {
        varchar id PK
        varchar advisor_id FK
        varchar title
        text description
        varchar image_url
        int display_order
        boolean is_published
    }

    bank_information {
        bigint id PK
        varchar advisor_id FK "UK"
        varchar bank_name
        varchar branch_name
        enum account_type
        varchar account_number
        varchar account_name
        boolean verified
    }
```

---

## テーブル関係図 / Table Relationships (Detailed)

### 認証・ユーザー管理 / Authentication & User Management

```
┌─────────────────┐
│   accounts      │  事業者、AS、アドバイザーの共通認証
│                 │
│ - id (PK)       │
│ - user_id (UK)  │
│ - role          │  'operator' | 'advisor_success' | 'advisor'
│ - status        │  'active' | 'inactive' | 'suspended'
└────────┬────────┘
         │
         ├──────────────────────────┐
         │                          │
         ▼                          ▼
┌─────────────────┐        ┌──────────────────┐
│ advisor_success │        │    advisors      │
│                 │        │                  │
│ - id (PK)       │        │ - id (PK)        │
│ - account_id(FK)│◄───┐   │ - account_id(FK) │
│ - name          │    │   │ - advisor_       │
│ - department    │    │   │   success_id(FK) │──┐
└─────────────────┘    │   │ - specialties    │  │
                       │   │ - cashback_rate  │  │
                       └───┤                  │  │
                           └──────────────────┘  │
                                    │            │
                                    ├────────────┘
                                    │ manages (1:N)
                                    │
                                    ▼
                           ┌─────────────────┐
                           │ portfolio_items │
                           └─────────────────┘
                           ┌─────────────────┐
                           │bank_information │
                           └─────────────────┘
```

### 案件管理フロー / Case Management Flow

```
┌──────────────┐
│  customers   │  顧客
│              │
│ - id (PK)    │
│ - name       │
│ - email      │
│ - phone      │
└──────┬───────┘
       │ has (1:N)
       ▼
┌──────────────┐
│    cases     │  案件
│              │
│ - id (PK)    │
│ - customer_id│ FK → customers
│ - assigned_  │ FK → advisors
│   advisor_id │
│ - status     │  担当者選定中 → 日程調整 → ... → 対応終了
│ - priority   │  高 | 中 | 低
│ - budget     │
└──────┬───────┘
       │ has (1:N)
       ├────────────┐
       │            │
       ▼            ▼
┌──────────────┐ ┌──────────────┐
│  case_tags   │ │  case_notes  │
│              │ │              │
│ - case_id(FK)│ │ - case_id(FK)│
│ - tag_name   │ │ - author_id  │
└──────────────┘ │ - content    │
                 └──────────────┘
       │ has (1:N)
       ▼
┌──────────────┐
│  proposals   │  提案
│              │
│ - id (PK)    │
│ - case_id(FK)│
│ - advisor_id │ FK → advisors
│ - status     │  下書き | 仮予約 | 提案中 | 決済完了
│ - itinerary  │  JSON
└──────┬───────┘
       │ includes (1:N)
       ├────────────────┐
       │                │
       ▼                ▼
┌─────────────────────┐ ┌─────────────────────┐
│proposal_            │ │proposal_            │
│accommodations       │ │activities           │
│                     │ │                     │
│ - proposal_id (FK)  │ │ - proposal_id (FK)  │
│ - accommodation_    │ │ - activity_id (FK)  │
│   id (FK)           │ │ - scheduled_date    │
│ - check_in_date     │ │ - participants      │
│ - check_out_date    │ │ - price             │
│ - price             │ │                     │
└─────────────────────┘ └─────────────────────┘
       │                         │
       ▼                         ▼
┌─────────────────────┐ ┌─────────────────────┐
│  accommodations     │ │    activities       │
│                     │ │                     │
│ - id (PK)           │ │ - id (PK)           │
│ - name              │ │ - name              │
│ - type              │ │ - category          │
│ - location          │ │ - location          │
│ - price_per_night   │ │ - price             │
│ - rating            │ │ - rating            │
└──────┬──────────────┘ └─────────────────────┘
       │ has (M:N)
       ▼
┌─────────────────────┐
│accommodation_       │
│amenities            │
│                     │
│ - accommodation_    │
│   id (FK)           │
│ - amenity_id (FK)   │
└─────────────────────┘
       │
       ▼
┌─────────────────────┐
│    amenities        │
│                     │
│ - id (PK)           │
│ - name              │  WiFi, 駐車場, レストラン
│ - category          │
└─────────────────────┘
```

### フォーム管理フロー / Form Management Flow

```
┌──────────────┐
│    forms     │  フォームテンプレート
│              │
│ - id (PK)    │
│ - name       │  旅行要望フォーム / レビューフォーム
│ - type       │  travel_request | review
│ - status     │  draft | active | inactive
└──────┬───────┘
       │ contains (1:N)
       ├────────────────┐
       │                │
       ▼                ▼
┌──────────────┐ ┌──────────────────┐
│form_questions│ │ form_responses   │
│              │ │                  │
│ - id (PK)    │ │ - id (PK)        │
│ - form_id(FK)│ │ - form_id (FK)   │
│ - question_  │ │ - case_id (FK)   │
│   text       │ │ - customer_id(FK)│
│ - question_  │ │ - respondent_name│
│   type       │ │ - submitted_at   │
│ - is_required│ └────────┬─────────┘
│ - options    │          │ contains (1:N)
└──────┬───────┘          ▼
       │           ┌──────────────────┐
       │           │  form_answers    │
       │           │                  │
       │           │ - id (PK)        │
       └───────────┤ - response_id(FK)│
                   │ - question_id(FK)│
                   │ - answer_text    │
                   │ - answer_number  │
                   │ - answer_json    │
                   └──────────────────┘
```

---

## データフロー / Data Flow

### 1. 新規案件作成フロー
```
顧客情報入力 → 顧客マッチング → 新規顧客登録 or 既存顧客統合
    ↓
案件作成 (cases)
    ↓
担当アドバイザーアサイン
    ↓
提案作成 (proposals)
    ↓
宿泊施設・アクティビティ追加
    ↓
顧客に提案送信
```

### 2. フォーム回答フロー
```
フォーム表示 (forms + form_questions)
    ↓
顧客が回答
    ↓
form_responses 作成
    ↓
各質問の回答を form_answers に保存
    ↓
案件・顧客と紐付け
```

### 3. アドバイザー登録フロー
```
アドバイザー登録申請
    ↓
accounts 作成 (role: advisor)
    ↓
advisors 作成
    ↓
(オプション) AS 割り当て
    ↓
口座情報登録 (bank_information)
    ↓
ポートフォリオ登録 (portfolio_items)
```

---

## インデックス戦略 / Index Strategy

### 検索パフォーマンス最適化

```sql
-- 案件一覧画面の高速化
CREATE INDEX idx_cases_advisor_status_priority
    ON cases(assigned_advisor_id, status, priority, created_at DESC);

-- 宿泊施設検索の高速化
CREATE INDEX idx_accommodations_search
    ON accommodations(region, type, available, price_per_night, rating DESC);

-- 顧客検索の高速化
CREATE INDEX idx_customers_search
    ON customers(status, name, email, phone);

-- フォーム回答履歴の高速化
CREATE INDEX idx_form_responses_lookup
    ON form_responses(form_id, submitted_at DESC);

-- 全文検索
CREATE FULLTEXT INDEX ft_accommodations
    ON accommodations(name, description);
```

---

## セキュリティ考慮事項 / Security Considerations

### Row-Level Security (RLS) 実装例

```sql
-- アドバイザーは自分の案件のみ閲覧
CREATE POLICY advisor_cases_policy ON cases
    FOR SELECT
    USING (
        assigned_advisor_id = current_user_advisor_id()
        OR current_user_role() = 'operator'
    );

-- ASは管理下のアドバイザーの案件のみ閲覧
CREATE POLICY as_cases_policy ON cases
    FOR SELECT
    USING (
        assigned_advisor_id IN (
            SELECT id FROM advisors
            WHERE advisor_success_id = current_user_as_id()
        )
        OR current_user_role() IN ('operator', 'advisor_success')
    );
```

---

## パフォーマンスチューニング / Performance Tuning

### 1. パーティショニング戦略

```sql
-- 案件テーブルを年単位でパーティション
CREATE TABLE cases (
    ...
) PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- フォーム回答を月単位でパーティション
CREATE TABLE form_responses (
    ...
) PARTITION BY RANGE (TO_DAYS(submitted_at)) (
    PARTITION p202401 VALUES LESS THAN (TO_DAYS('2024-02-01')),
    PARTITION p202402 VALUES LESS THAN (TO_DAYS('2024-03-01')),
    ...
);
```

### 2. マテリアライズドビュー

```sql
-- アドバイザーの統計情報キャッシュ
CREATE MATERIALIZED VIEW mv_advisor_stats AS
SELECT
    a.id,
    a.name,
    COUNT(c.id) as total_cases,
    COUNT(CASE WHEN c.status NOT IN ('対応終了', 'キャンセル') THEN 1 END) as active_cases,
    AVG(c.budget) as avg_budget,
    MAX(c.created_at) as last_case_date
FROM advisors a
LEFT JOIN cases c ON c.assigned_advisor_id = a.id
GROUP BY a.id, a.name;

-- 定期更新（毎時）
REFRESH MATERIALIZED VIEW mv_advisor_stats;
```

---

## バックアップ・リストア戦略 / Backup & Restore Strategy

### バックアップ計画

```bash
# 毎日の完全バックアップ (02:00 AM)
0 2 * * * mysqldump --all-databases --single-transaction > backup_$(date +\%Y\%m\%d).sql

# 時間ごとの増分バックアップ
0 * * * * mysqldump --databases travel_advisor --where="updated_at >= DATE_SUB(NOW(), INTERVAL 1 HOUR)"

# 重要テーブルのリアルタイムレプリケーション
- cases
- proposals
- customers
- form_responses
- accounts
```

---

**データベース設計完了 / Database Design Completed**
