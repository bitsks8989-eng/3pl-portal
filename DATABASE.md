# 3PL 고객 포털 - 데이터베이스 스키마

## Supabase 테이블 구조

### 1. profiles 테이블
사용자 기본 정보를 저장합니다.

```sql
create table profiles (
  id uuid references auth.users on delete cascade primary key,
  email text not null,
  role text not null default 'customer', -- 'admin' | 'customer'
  created_at timestamp with time zone default timezone('utc'::text, now()) not null,
  updated_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- RLS 정책
alter table profiles enable row level security;

create policy "Public profiles are viewable by everyone"
  on profiles for select
  using ( true );

create policy "Users can update own profile"
  on profiles for update
  using ( auth.uid() = id );
```

### 2. customers 테이블
고객사 정보와 Packiyo 연동 ID를 저장합니다.

```sql
create table customers (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references profiles(id) on delete cascade not null,
  company_name text not null,
  packiyo_customer_id text not null unique,
  is_active boolean default true,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null,
  updated_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- RLS 정책
alter table customers enable row level security;

create policy "Customers can view own data"
  on customers for select
  using ( auth.uid() = user_id );

create policy "Admin can manage all customers"
  on customers for all
  using (
    exists (
      select 1 from profiles
      where profiles.id = auth.uid()
      and profiles.role = 'admin'
    )
  );
```

## 초기 관리자 계정 설정

```sql
-- 관리자 계정 생성 후 profiles 테이블에 role 설정
insert into profiles (id, email, role)
values ('admin-user-uuid', 'admin@company.com', 'admin');
```

## 환경 변수 설정

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Packiyo API
PACKIYO_API_URL=https://api.packiyo.com
PACKIYO_API_TOKEN=your_packiyo_api_token
```
