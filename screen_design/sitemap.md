# サイトマップ / Sitemap

## トラベルアドバイザーシステム / Travel Advisor System

### 1. 認証 / Authentication
```
/ (Root - Redirects to /cases)
│
├─ /login [S0001]
│  └─ ログイン / Login
│
└─ /advisors/register [S0002]
   └─ アドバイザー登録 / Advisor Registration
```

### 2. 案件管理 / Case Management
```
/cases [S0003]
├─ 案件管理（ダッシュボード）/ Case Management (Dashboard)
│
├─ /cases/[id]/edit [S0004]
│  └─ 案件編集 / Case Edit
│  └─ 個別案件（例：CASE-001, CASE-002 など）
│
└─ /cases/[id]/proposals/new [S0005]
   └─ 新規提案作成 / New Proposal Creation
```

### 3. アドバイザー管理 / Advisor Management
```
/advisors [S0006]
├─ アドバイザー管理 / Advisor Management
│
├─ /advisors/new [S0007]
│  └─ アドバイザー新規登録 / New Advisor Registration
│  └─ ※事業者（Operator）のみアクセス可
│
└─ /advisors/[id]/edit [S0008]
   └─ アドバイザー編集 / Advisor Edit
   └─ 個別アドバイザー（例：ADV-001, ADV-002 など）
```

### 4. 顧客管理 / Customer Management
```
/customers [S0009]
├─ 顧客管理 / Customer Management
│
├─ /customers/[id] [S0010]
│  └─ 顧客詳細 / Customer Detail
│  └─ 個別顧客（例：CUST-001, CUST-002 など）
│
└─ /customers/[id]/edit [S0011]
   └─ 顧客編集 / Customer Edit
```

### 5. 宿泊施設検索 / Accommodation Search
```
/accommodations [S0012]
└─ 宿泊施設検索 / Accommodation Search
   └─ 検索・フィルター機能
```

### 6. フォーム管理 / Form Management
```
/forms [S0013]
├─ フォーム管理 / Form Management
│  └─ ※事業者（Operator）のみアクセス可
│
├─ /forms/new [S0014]
│  └─ フォーム新規作成 / New Form Creation
│
├─ /forms/[id]/edit [S0015]
│  └─ フォーム編集 / Form Edit
│  └─ 個別フォーム（例：FORM-001, FORM-002 など）
│
└─ /forms/[id]/responses [S0016]
   └─ フォーム回答一覧 / Form Responses
```

### 7. 提案管理 / Proposal Management
```
/proposals [S0017]
├─ 提案一覧 / Proposal List
│
├─ /proposals/new [S0018]
│  └─ 提案新規作成 / New Proposal Creation
│
└─ /proposals/[id] [S0019]
   └─ 提案詳細 / Proposal Detail
   └─ 個別提案（例：PROP-001, PROP-002 など）
```

### 8. 検索 / Search
```
/search [S0020]
└─ 宿泊施設・ツアー検索 / Accommodation & Tour Search
   ├─ ホテル検索
   ├─ 価格フィルター
   ├─ 設備フィルター
   └─ 並び替え機能
```

### 9. 設定 / Settings
```
/settings [S0021]
├─ 設定 / Settings
│  ├─ プロフィール設定 / Profile Settings
│  ├─ 口座情報 / Bank Information
│  ├─ ポートフォリオ管理 / Portfolio Management
│  └─ アカウント切り替え / Account Switching
│
├─ /settings/portfolio/new [S0022]
│  └─ ポートフォリオ新規作成 / New Portfolio Creation
│
└─ /settings/portfolio/[id]/edit [S0023]
   └─ ポートフォリオ編集 / Portfolio Edit
```

### 10. アカウント管理 / Account Management
```
/accounts [S0024]
├─ アカウント管理 / Account Management
│  └─ ※事業者（Operator）のみアクセス可
│
├─ /accounts/new [S0025]
│  └─ アカウント新規登録 / New Account Registration
│  └─ 事業者・AS（Advisor Success）アカウント作成
│
└─ /accounts/[id]/edit [S0026]
   └─ アカウント編集 / Account Edit
   └─ 個別アカウント（例：ACC-001, ACC-002 など）
```

## 権限レベル / Permission Levels

### 事業者（Operator） - マスター権限
- すべての画面にアクセス可能
- 全データの閲覧・編集・削除が可能
- アドバイザー、AS、アカウントの管理が可能
- フォーム管理が可能

### アドバイザーサクセス（Advisor Success）
- 担当アドバイザーの情報閲覧・編集
- 担当アドバイザーの案件閲覧
- 限定的な管理機能

### アドバイザー（Advisor）
- 自分の案件のみ閲覧・編集
- 自分の顧客情報の閲覧
- 提案作成・編集
- プロフィール・設定の管理

## 主要機能 / Key Features

1. **案件管理** - ステータス管理、担当者アサイン、進捗追跡
2. **アドバイザー管理** - アドバイザー情報、専門分野、キャッシュバック率管理
3. **顧客管理** - 顧客情報の統合管理、案件履歴
4. **提案作成** - 旅行プランの提案、宿泊施設・アクティビティの選定
5. **フォーム管理** - 旅行要望フォーム、レビューフォームのカスタマイズ
6. **検索機能** - 宿泊施設、ツアーの検索とフィルタリング
7. **権限管理** - 役割に応じたアクセス制御
8. **ポートフォリオ** - アドバイザーの実績・事例紹介

## 技術スタック / Tech Stack

- **Framework**: Next.js 14 (App Router)
- **UI Library**: React 19
- **Styling**: Tailwind CSS 4
- **UI Components**: Radix UI, shadcn/ui
- **Language**: TypeScript
