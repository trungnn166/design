# Database Design

## Travel Advisor System

---

## Table of Contents

1. [ER Diagram](#er-diagram)
2. [Table Definitions](#table-definitions)
3. [Relationships](#relationships)
4. [Indexes](#indexes)
5. [Constraints](#constraints)

---

## ER Diagram

```
accounts (Accounts)
    ├─── 1:1 ──→ advisors (Advisors)
    └─── 1:1 ──→ advisor_success (Advisor Success)

advisor_success (Advisor Success)
    └─── 1:N ──→ advisors (Manages Advisors)

advisors (Advisors)
    ├─── 1:N ──→ cases (Assigned Cases)
    ├─── 1:N ──→ portfolio_items (Portfolio)
    └─── 1:1 ──→ bank_information (Bank Information)

customers (Customers)
    └─── 1:N ──→ cases (Cases)

cases (Cases)
    ├─── 1:N ──→ proposals (Proposals)
    ├─── M:N ──→ case_tags (Tags)
    └─── 1:N ──→ case_notes (Notes)

proposals (Proposals)
    ├─── M:N ──→ accommodations (Accommodations)
    └─── M:N ──→ activities (Activities)

forms (Form Templates)
    ├─── 1:N ──→ form_questions (Questions)
    └─── 1:N ──→ form_responses (Responses)

form_responses (Form Responses)
    └─── 1:N ──→ form_answers (Answer Details)

accommodations (Accommodations)
    └─── M:N ──→ amenities (Amenities)
```

---

## Table Definitions

### 1. accounts (Accounts)

Authentication and login account information

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Account ID (PK) |
| user_id | VARCHAR(100) | NO | - | User ID (Email Address) |
| password_hash | VARCHAR(255) | NO | - | Password Hash |
| role | ENUM | NO | 'advisor' | Role ('operator', 'advisor_success', 'advisor') |
| status | ENUM | NO | 'active' | Status ('active', 'inactive', 'suspended') |
| last_login_at | DATETIME | YES | NULL | Last Login Timestamp |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Indexes:**
- PRIMARY KEY: id
- UNIQUE: user_id
- INDEX: role, status

---

### 2. advisors (Advisors)

Detailed information about advisors

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Advisor ID (PK) e.g., ADV-001 |
| account_id | VARCHAR(50) | NO | - | Account ID (FK) |
| advisor_success_id | VARCHAR(50) | YES | NULL | Assigned AS ID (FK) |
| name | VARCHAR(100) | NO | - | Full Name |
| name_kana | VARCHAR(100) | YES | NULL | Name (Katakana) |
| email | VARCHAR(255) | NO | - | Email Address |
| phone | VARCHAR(20) | YES | NULL | Phone Number |
| specialties | JSON | YES | NULL | Specialties ['domestic', 'hot springs'] |
| self_pr | TEXT | YES | NULL | Self PR |
| travel_style | TEXT | YES | NULL | Travel Style |
| introduction | TEXT | YES | NULL | Detailed Introduction |
| avatar_url | VARCHAR(500) | YES | NULL | Avatar Image URL |
| cashback_rate | DECIMAL(5,2) | NO | 5.00 | Cashback Rate (%) |
| total_cases | INT | NO | 0 | Total Cases Count |
| active_cases | INT | NO | 0 | Active Cases Count |
| joined_at | DATE | NO | - | Join Date |
| status | ENUM | NO | 'active' | Status ('active', 'inactive') |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: account_id → accounts(id)
- FOREIGN KEY: advisor_success_id → advisor_success(id)
- INDEX: email, status, advisor_success_id

---

### 3. advisor_success (Advisor Success)

Advisor Success information

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | AS ID (PK) e.g., AS-001 |
| account_id | VARCHAR(50) | NO | - | Account ID (FK) |
| name | VARCHAR(100) | NO | - | Full Name |
| email | VARCHAR(255) | NO | - | Email Address |
| phone | VARCHAR(20) | YES | NULL | Phone Number |
| department | VARCHAR(100) | YES | NULL | Department |
| managed_advisors_count | INT | NO | 0 | Managed Advisors Count |
| status | ENUM | NO | 'active' | Status ('active', 'inactive') |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: account_id → accounts(id)
- INDEX: email, status

---

### 4. customers (Customers)

Customer information

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Customer ID (PK) e.g., CUST-001 |
| name | VARCHAR(100) | NO | - | Full Name |
| name_kana | VARCHAR(100) | YES | NULL | Name (Katakana) |
| email | VARCHAR(255) | NO | - | Email Address |
| phone | VARCHAR(20) | NO | - | Phone Number |
| birth_date | DATE | YES | NULL | Date of Birth |
| address | TEXT | YES | NULL | Address |
| postal_code | VARCHAR(10) | YES | NULL | Postal Code |
| total_cases | INT | NO | 0 | Total Cases Count |
| total_spent | DECIMAL(12,2) | NO | 0.00 | Total Amount Spent |
| status | ENUM | NO | 'active' | Status ('new', 'active', 'inactive') |
| notes | TEXT | YES | NULL | Notes |
| registered_at | DATETIME | NO | CURRENT_TIMESTAMP | Registration Date |
| last_visit_at | DATETIME | YES | NULL | Last Visit Date |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Indexes:**
- PRIMARY KEY: id
- UNIQUE: (name, phone) - Identify customer by name and phone combination
- INDEX: email, phone, status

---

### 5. cases (Cases)

Travel case information

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Case ID (PK) e.g., CASE-001 |
| customer_id | VARCHAR(50) | NO | - | Customer ID (FK) |
| assigned_advisor_id | VARCHAR(50) | YES | NULL | Assigned Advisor ID (FK) |
| destination | VARCHAR(200) | NO | - | Destination |
| travel_start_date | DATE | YES | NULL | Travel Start Date |
| travel_end_date | DATE | YES | NULL | Travel End Date |
| duration | VARCHAR(50) | YES | NULL | Duration e.g., 3 nights 4 days |
| guests_count | INT | NO | 1 | Number of Guests |
| budget | DECIMAL(12,2) | YES | NULL | Budget |
| budget_display | VARCHAR(50) | YES | NULL | Budget Display e.g., ¥220,000 |
| status | ENUM | NO | 'advisor_selection' | Status |
| priority | ENUM | NO | 'medium' | Priority ('high', 'medium', 'low') |
| notes | TEXT | YES | NULL | Requirements/Notes |
| zoom_availability | BOOLEAN | NO | FALSE | Zoom Available |
| zoom_date | DATE | YES | NULL | Zoom Date |
| zoom_meeting_url | VARCHAR(500) | YES | NULL | Zoom Meeting URL |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Last Updated At |

**Status Values:**
- advisor_selection (Selecting Advisor)
- schedule_pre_adjustment (Pre-Schedule Adjustment)
- schedule_adjusting (Adjusting Schedule)
- schedule_confirmed (Schedule Confirmed)
- proposing (Proposing)
- booking_arranged (Booking Arranged)
- change_processing (Processing Changes)
- trip_completed (Trip Completed)
- review_requested (Review Requested)
- review_completed (Review Completed)
- case_closed (Case Closed)

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: customer_id → customers(id)
- FOREIGN KEY: assigned_advisor_id → advisors(id)
- INDEX: status, priority, assigned_advisor_id, travel_start_date

---

### 6. case_tags (Case Tags)

Case tags management (many-to-many)

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | Tag ID (PK) |
| case_id | VARCHAR(50) | NO | - | Case ID (FK) |
| tag_name | VARCHAR(50) | NO | - | Tag Name e.g., resort, family trip |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: case_id → cases(id)
- INDEX: (case_id, tag_name)
- INDEX: tag_name

---

### 7. case_notes (Case Notes)

Additional notes and history for cases

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | Note ID (PK) |
| case_id | VARCHAR(50) | NO | - | Case ID (FK) |
| author_id | VARCHAR(50) | NO | - | Author ID (FK: accounts) |
| note_type | ENUM | NO | 'general' | Note Type ('general', 'status_change', 'communication') |
| content | TEXT | NO | - | Note Content |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: case_id → cases(id)
- FOREIGN KEY: author_id → accounts(id)
- INDEX: case_id, created_at

---

### 8. proposals (Proposals)

Travel proposal information

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Proposal ID (PK) e.g., PROP-001 |
| case_id | VARCHAR(50) | NO | - | Case ID (FK) |
| advisor_id | VARCHAR(50) | NO | - | Creator Advisor ID (FK) |
| title | VARCHAR(200) | NO | - | Proposal Title |
| description | TEXT | YES | NULL | Proposal Description |
| destination | VARCHAR(200) | NO | - | Destination |
| duration | VARCHAR(50) | YES | NULL | Duration |
| guests_count | INT | NO | 1 | Number of Guests |
| total_budget | DECIMAL(12,2) | YES | NULL | Total Budget |
| budget_display | VARCHAR(50) | YES | NULL | Budget Display |
| status | ENUM | NO | 'draft' | Status |
| itinerary | JSON | YES | NULL | Itinerary Details (JSON format) |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |
| submitted_at | DATETIME | YES | NULL | Submitted At |
| approved_at | DATETIME | YES | NULL | Approved At |

**Status Values:**
- draft (Draft)
- tentative_booking (Tentative Booking)
- proposing (Proposing)
- payment_completed (Payment Completed)
- cancelled (Cancelled)
- rejected (Rejected)

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: case_id → cases(id)
- FOREIGN KEY: advisor_id → advisors(id)
- INDEX: case_id, status, advisor_id

---

### 9. accommodations (Accommodations)

Accommodation master data

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Accommodation ID (PK) e.g., ACC-001 |
| name | VARCHAR(200) | NO | - | Facility Name |
| name_en | VARCHAR(200) | YES | NULL | Facility Name (English) |
| type | ENUM | NO | 'hotel' | Facility Type |
| location | VARCHAR(200) | NO | - | Location |
| area | VARCHAR(100) | YES | NULL | Area |
| region | ENUM | NO | 'domestic' | Region ('domestic', 'international') |
| address | TEXT | YES | NULL | Address |
| latitude | DECIMAL(10,8) | YES | NULL | Latitude |
| longitude | DECIMAL(11,8) | YES | NULL | Longitude |
| stars | INT | YES | NULL | Star Rating (1-5) |
| rating | DECIMAL(3,2) | YES | NULL | User Rating (0.0-5.0) |
| review_count | INT | NO | 0 | Review Count |
| price_per_night | DECIMAL(12,2) | YES | NULL | Price Per Night |
| original_price | DECIMAL(12,2) | YES | NULL | Original Price |
| description | TEXT | YES | NULL | Description |
| image_url | VARCHAR(500) | YES | NULL | Main Image URL |
| cancellation_policy | TEXT | YES | NULL | Cancellation Policy |
| available | BOOLEAN | NO | TRUE | Available Flag |
| external_url | VARCHAR(500) | YES | NULL | External Booking URL |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Type Values:**
- hotel (Hotel)
- ryokan (Japanese Inn)
- business_hotel (Business Hotel)
- guesthouse (Guesthouse)
- resort (Resort Hotel)
- vacation_rental (Vacation Rental)

**Indexes:**
- PRIMARY KEY: id
- INDEX: region, type, available
- INDEX: price_per_night, rating
- FULLTEXT: name, description

---

### 10. proposal_accommodations (Proposal Accommodations)

Junction table for proposals and accommodations (many-to-many)

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | ID (PK) |
| proposal_id | VARCHAR(50) | NO | - | Proposal ID (FK) |
| accommodation_id | VARCHAR(50) | NO | - | Accommodation ID (FK) |
| check_in_date | DATE | YES | NULL | Check-in Date |
| check_out_date | DATE | YES | NULL | Check-out Date |
| nights | INT | YES | NULL | Number of Nights |
| rooms | INT | YES | 1 | Number of Rooms |
| guests | INT | YES | 1 | Number of Guests |
| room_type | VARCHAR(100) | YES | NULL | Room Type |
| price | DECIMAL(12,2) | YES | NULL | Price |
| notes | TEXT | YES | NULL | Notes |
| display_order | INT | NO | 0 | Display Order |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: proposal_id → proposals(id)
- FOREIGN KEY: accommodation_id → accommodations(id)
- INDEX: proposal_id, display_order

---

### 11. amenities (Amenities)

Accommodation amenities master data

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Amenity ID (PK) |
| name | VARCHAR(100) | NO | - | Amenity Name |
| name_en | VARCHAR(100) | YES | NULL | Amenity Name (English) |
| category | VARCHAR(50) | YES | NULL | Category e.g., basic, leisure |
| icon | VARCHAR(50) | YES | NULL | Icon Name |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |

**Examples:**
- WiFi (wifi)
- Parking (parking)
- Restaurant (restaurant)
- Hot Spring (onsen)
- Gym (gym)

**Indexes:**
- PRIMARY KEY: id
- INDEX: category

---

### 12. accommodation_amenities (Accommodation Amenities)

Junction table for accommodations and amenities (many-to-many)

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | ID (PK) |
| accommodation_id | VARCHAR(50) | NO | - | Accommodation ID (FK) |
| amenity_id | VARCHAR(50) | NO | - | Amenity ID (FK) |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: accommodation_id → accommodations(id)
- FOREIGN KEY: amenity_id → amenities(id)
- UNIQUE: (accommodation_id, amenity_id)

---

### 13. forms (Form Templates)

Form template definitions

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Form ID (PK) e.g., FORM-001 |
| name | VARCHAR(200) | NO | - | Form Name |
| type | ENUM | NO | - | Form Type |
| description | TEXT | YES | NULL | Description |
| status | ENUM | NO | 'draft' | Status |
| is_editable | BOOLEAN | NO | TRUE | Editable Flag |
| submissions_count | INT | NO | 0 | Submissions Count |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Type Values:**
- travel_request (Travel Request Form)
- review (Review Form)
- survey (Survey)

**Status Values:**
- draft (Draft)
- active (Active)
- inactive (Inactive)

**Indexes:**
- PRIMARY KEY: id
- INDEX: type, status

---

### 14. form_questions (Form Questions)

Form question items

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | Question ID (PK) |
| form_id | VARCHAR(50) | NO | - | Form ID (FK) |
| question_text | TEXT | NO | - | Question Text |
| question_type | ENUM | NO | 'text' | Question Type |
| is_required | BOOLEAN | NO | FALSE | Required Flag |
| options | JSON | YES | NULL | Options (for multiple choice) |
| placeholder | VARCHAR(200) | YES | NULL | Placeholder |
| validation_rules | JSON | YES | NULL | Validation Rules |
| display_order | INT | NO | 0 | Display Order |
| is_fixed | BOOLEAN | NO | FALSE | Fixed Field Flag (cannot delete) |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Question Types:**
- text (Text)
- textarea (Long Text)
- email (Email)
- phone (Phone)
- number (Number)
- date (Date)
- select (Select)
- radio (Radio Button)
- checkbox (Checkbox)
- rating (Rating)

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: form_id → forms(id)
- INDEX: form_id, display_order

---

### 15. form_responses (Form Responses)

Form responses (response set)

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Response ID (PK) e.g., RES-001 |
| form_id | VARCHAR(50) | NO | - | Form ID (FK) |
| case_id | VARCHAR(50) | YES | NULL | Related Case ID (FK) |
| customer_id | VARCHAR(50) | YES | NULL | Customer ID (FK) |
| respondent_name | VARCHAR(100) | YES | NULL | Respondent Name |
| respondent_email | VARCHAR(255) | YES | NULL | Respondent Email |
| respondent_phone | VARCHAR(20) | YES | NULL | Respondent Phone |
| submitted_at | DATETIME | NO | CURRENT_TIMESTAMP | Submitted At |
| ip_address | VARCHAR(45) | YES | NULL | IP Address |
| user_agent | VARCHAR(500) | YES | NULL | User Agent |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: form_id → forms(id)
- FOREIGN KEY: case_id → cases(id)
- FOREIGN KEY: customer_id → customers(id)
- INDEX: form_id, submitted_at

---

### 16. form_answers (Form Answers)

Answers to each form question

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | Answer ID (PK) |
| response_id | VARCHAR(50) | NO | - | Response ID (FK) |
| question_id | BIGINT | NO | - | Question ID (FK) |
| answer_text | TEXT | YES | NULL | Answer Text |
| answer_number | DECIMAL(15,2) | YES | NULL | Answer Number |
| answer_date | DATE | YES | NULL | Answer Date |
| answer_json | JSON | YES | NULL | Answer JSON (for multiple selections) |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: response_id → form_responses(id)
- FOREIGN KEY: question_id → form_questions(id)
- INDEX: response_id, question_id

---

### 17. portfolio_items (Portfolio Items)

Advisor achievements and case studies

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Portfolio ID (PK) |
| advisor_id | VARCHAR(50) | NO | - | Advisor ID (FK) |
| title | VARCHAR(200) | NO | - | Title |
| description | TEXT | YES | NULL | Description |
| destination | VARCHAR(200) | YES | NULL | Destination |
| duration | VARCHAR(50) | YES | NULL | Duration |
| image_url | VARCHAR(500) | YES | NULL | Image URL |
| display_order | INT | NO | 0 | Display Order |
| is_published | BOOLEAN | NO | TRUE | Published Flag |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: advisor_id → advisors(id)
- INDEX: advisor_id, display_order, is_published

---

### 18. bank_information (Bank Information)

Advisor bank account information

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | ID (PK) |
| advisor_id | VARCHAR(50) | NO | - | Advisor ID (FK) |
| bank_name | VARCHAR(100) | NO | - | Bank Name |
| bank_code | VARCHAR(10) | YES | NULL | Bank Code |
| branch_name | VARCHAR(100) | NO | - | Branch Name |
| branch_code | VARCHAR(10) | YES | NULL | Branch Code |
| account_type | ENUM | NO | 'checking' | Account Type ('checking', 'savings') |
| account_number | VARCHAR(20) | NO | - | Account Number |
| account_name | VARCHAR(100) | NO | - | Account Name |
| account_name_kana | VARCHAR(100) | YES | NULL | Account Name (Kana) |
| verified | BOOLEAN | NO | FALSE | Verified Flag |
| verified_at | DATETIME | YES | NULL | Verified At |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: advisor_id → advisors(id)
- UNIQUE: advisor_id

---

### 19. activities (Activities)

Tourism and activities master data

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | VARCHAR(50) | NO | - | Activity ID (PK) |
| name | VARCHAR(200) | NO | - | Activity Name |
| category | VARCHAR(50) | YES | NULL | Category |
| location | VARCHAR(200) | YES | NULL | Location |
| description | TEXT | YES | NULL | Description |
| duration | VARCHAR(50) | YES | NULL | Duration |
| price | DECIMAL(12,2) | YES | NULL | Price |
| image_url | VARCHAR(500) | YES | NULL | Image URL |
| rating | DECIMAL(3,2) | YES | NULL | Rating |
| available | BOOLEAN | NO | TRUE | Available Flag |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |
| updated_at | DATETIME | NO | CURRENT_TIMESTAMP | Updated At |

**Indexes:**
- PRIMARY KEY: id
- INDEX: category, available
- FULLTEXT: name, description

---

### 20. proposal_activities (Proposal Activities)

Junction table for proposals and activities (many-to-many)

| Column | Type | NULL | Default | Description |
|--------|------|------|---------|-------------|
| id | BIGINT | NO | AUTO_INCREMENT | ID (PK) |
| proposal_id | VARCHAR(50) | NO | - | Proposal ID (FK) |
| activity_id | VARCHAR(50) | NO | - | Activity ID (FK) |
| scheduled_date | DATE | YES | NULL | Scheduled Date |
| scheduled_time | TIME | YES | NULL | Scheduled Time |
| participants | INT | YES | 1 | Number of Participants |
| price | DECIMAL(12,2) | YES | NULL | Price |
| notes | TEXT | YES | NULL | Notes |
| display_order | INT | NO | 0 | Display Order |
| created_at | DATETIME | NO | CURRENT_TIMESTAMP | Created At |

**Indexes:**
- PRIMARY KEY: id
- FOREIGN KEY: proposal_id → proposals(id)
- FOREIGN KEY: activity_id → activities(id)
- INDEX: proposal_id, display_order

---

## Relationships

### Primary Relationships

```sql
-- Accounts → Advisors (1:1)
accounts.id → advisors.account_id

-- Accounts → Advisor Success (1:1)
accounts.id → advisor_success.account_id

-- Advisor Success → Advisors (1:N) - Management
advisor_success.id → advisors.advisor_success_id

-- Customers → Cases (1:N)
customers.id → cases.customer_id

-- Advisors → Cases (1:N) - Assignment
advisors.id → cases.assigned_advisor_id

-- Cases → Proposals (1:N)
cases.id → proposals.case_id

-- Advisors → Proposals (1:N) - Creator
advisors.id → proposals.advisor_id

-- Proposals ↔ Accommodations (M:N)
proposals.id ↔ proposal_accommodations ↔ accommodations.id

-- Proposals ↔ Activities (M:N)
proposals.id ↔ proposal_activities ↔ activities.id

-- Accommodations ↔ Amenities (M:N)
accommodations.id ↔ accommodation_amenities ↔ amenities.id

-- Forms → Questions (1:N)
forms.id → form_questions.form_id

-- Forms → Responses (1:N)
forms.id → form_responses.form_id

-- Responses → Answers (1:N)
form_responses.id → form_answers.response_id

-- Advisors → Portfolio (1:N)
advisors.id → portfolio_items.advisor_id

-- Advisors → Bank Information (1:1)
advisors.id → bank_information.advisor_id

-- Cases → Tags (M:N)
cases.id ↔ case_tags

-- Cases → Notes (1:N)
cases.id → case_notes.case_id
```

---

## Indexes

### Recommended Indexes for Performance Optimization

```sql
-- Case search
CREATE INDEX idx_cases_status_priority ON cases(status, priority);
CREATE INDEX idx_cases_advisor_status ON cases(assigned_advisor_id, status);
CREATE INDEX idx_cases_travel_dates ON cases(travel_start_date, travel_end_date);

-- Accommodation search
CREATE INDEX idx_accommodations_search ON accommodations(region, type, available, price_per_night);
CREATE INDEX idx_accommodations_rating ON accommodations(rating DESC, review_count DESC);

-- Form response search
CREATE INDEX idx_form_responses_form_date ON form_responses(form_id, submitted_at DESC);

-- Customer search
CREATE INDEX idx_customers_name_phone ON customers(name, phone);

-- Full-text search
CREATE FULLTEXT INDEX ft_accommodations_search ON accommodations(name, description);
CREATE FULLTEXT INDEX ft_activities_search ON activities(name, description);
```

---

## Constraints

### Data Integrity Constraints

1. **Cascading Deletes**
```sql
-- Delete related proposals, tags, and notes when case is deleted
ALTER TABLE proposals ADD CONSTRAINT fk_proposals_case
    FOREIGN KEY (case_id) REFERENCES cases(id) ON DELETE CASCADE;

ALTER TABLE case_tags ADD CONSTRAINT fk_case_tags_case
    FOREIGN KEY (case_id) REFERENCES cases(id) ON DELETE CASCADE;

ALTER TABLE case_notes ADD CONSTRAINT fk_case_notes_case
    FOREIGN KEY (case_id) REFERENCES cases(id) ON DELETE CASCADE;
```

2. **Check Constraints**
```sql
-- Stars must be between 1-5
ALTER TABLE accommodations ADD CONSTRAINT chk_stars
    CHECK (stars >= 1 AND stars <= 5);

-- Rating must be between 0.0-5.0
ALTER TABLE accommodations ADD CONSTRAINT chk_rating
    CHECK (rating >= 0.0 AND rating <= 5.0);

-- Cashback rate must be between 0-100%
ALTER TABLE advisors ADD CONSTRAINT chk_cashback_rate
    CHECK (cashback_rate >= 0.0 AND cashback_rate <= 100.0);

-- Guests count must be at least 1
ALTER TABLE cases ADD CONSTRAINT chk_guests_count
    CHECK (guests_count >= 1);

-- Travel end date must be on or after start date
ALTER TABLE cases ADD CONSTRAINT chk_travel_dates
    CHECK (travel_end_date >= travel_start_date);
```

3. **Unique Constraints**
```sql
-- Customer identified by name and phone combination
ALTER TABLE customers ADD CONSTRAINT uk_customers_name_phone
    UNIQUE (name, phone);

-- Advisor can have only one bank account
ALTER TABLE bank_information ADD CONSTRAINT uk_bank_advisor
    UNIQUE (advisor_id);

-- No duplicate accommodation in same proposal
ALTER TABLE proposal_accommodations ADD CONSTRAINT uk_proposal_accommodation
    UNIQUE (proposal_id, accommodation_id);
```

---

## Initial Data

### Amenities Master Data
```sql
INSERT INTO amenities (id, name, name_en, category, icon) VALUES
('AME-001', 'WiFi', 'WiFi', 'basic', 'wifi'),
('AME-002', 'Parking', 'Parking', 'basic', 'parking'),
('AME-003', 'Restaurant', 'Restaurant', 'dining', 'restaurant'),
('AME-004', 'Breakfast Included', 'Breakfast Included', 'dining', 'breakfast'),
('AME-005', 'Hot Spring', 'Hot Spring', 'leisure', 'onsen'),
('AME-006', 'Gym', 'Gym', 'leisure', 'gym'),
('AME-007', 'Pool', 'Pool', 'leisure', 'pool'),
('AME-008', 'Spa', 'Spa', 'leisure', 'spa');
```

---

## Data Migration Strategy

### Phase 1: Basic Master Data
1. accounts (administrator accounts)
2. amenities (amenities master)
3. advisor_success (AS accounts)
4. advisors (advisors)

### Phase 2: Transaction Data
1. customers (customers)
2. cases (cases)
3. proposals (proposals)

### Phase 3: Related Data
1. accommodations (accommodations)
2. activities (activities)
3. forms (forms)
4. portfolio_items (portfolio)

---

## Backup Strategy

1. **Daily Backup**: Full backup of all tables
2. **Hourly Incremental Backup**: Transaction logs
3. **Retention Period**: 30 days
4. **Critical Tables**: cases, proposals, customers, form_responses

---

## Security

### Data Encryption
- `password_hash`: bcrypt hashing
- `bank_information`: encryption recommended for sensitive data
- Personal Information (PII): GDPR/privacy law compliance

### Access Control
- Role-based data access control
- Row-Level Security (RLS) implementation recommended
- Audit log recording

---

## Performance Optimization

1. **Partitioning**
   - `cases`: partition by creation year/month
   - `form_responses`: partition by submission year/month

2. **Caching**
   - Advisor information
   - Accommodation master data
   - Form templates

3. **Query Optimization**
   - Avoid N+1 problem
   - Use appropriate JOINs
   - Query analysis with EXPLAIN

---

## Scalability

### Future Extension Points
1. **Multi-language Support**: Add language-specific columns
2. **Notification System**: Add notifications table
3. **Payment System**: Add payments, transactions tables
4. **Review System**: Add reviews, ratings tables
5. **Messaging**: Add messages, conversations tables
6. **File Management**: Add files, attachments tables

---

**Last Updated**: 2026-01-06
**Version**: 1.0
