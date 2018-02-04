# DB設計
## users
- id: string
- name: string
- sex: string
- birthday: date
- mail: string
- hashed_password: string
- salt: string
- created_at: date
- updated_at: date

## articles
- id: integer
- user_id: ref(user(id))
- user_name: string
- url: string
- image: string
- comment: string
- good: string
- bad: string
- created_at: date
- update_at: date

## assets
- id: string
- user_id: ref(user(id))
- amount: double
- price_jpy: double
- created_at: date
- update_at: date