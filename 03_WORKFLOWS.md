# JCC OS – Database Schema

Recommended stack: Supabase/PostgreSQL.

## Tables

### users

- id uuid primary key
- full_name text
- email text
- username text
- role enum: owner, manager, employee
- status enum: active, disabled
- created_at timestamptz
- last_login_at timestamptz

### user_operational_roles

- id uuid primary key
- user_id uuid references users
- role enum: booking_employee, task_employee
- created_at timestamptz

### hotels

- id uuid primary key
- name text
- is_default boolean
- is_active boolean
- created_at timestamptz

### room_types

- id uuid primary key
- hotel_id uuid references hotels
- name text
- is_active boolean

### booking_cases

- id uuid primary key
- booking_number text unique nullable until active
- status enum
- current_owner_type enum: manager, booking_employee, hotel, customer, system
- manager_id uuid references users
- booking_employee_id uuid references users nullable
- hotel_id uuid references hotels
- linked_contact_name text nullable
- guest_full_name text nullable
- phone text nullable
- detected_country text nullable
- email text nullable
- no_credit_card boolean default false
- payment_link_status enum nullable
- payment_link_url text nullable
- payment_link_expires_at timestamptz nullable
- internal_notes text nullable
- hotel_notes text nullable
- is_draft boolean default true
- priority enum
- created_at timestamptz
- updated_at timestamptz
- archived_at timestamptz nullable
- closed_at timestamptz nullable

### room_items

- id uuid primary key
- booking_case_id uuid references booking_cases
- hotel_id uuid references hotels
- room_type_id uuid references room_types nullable
- room_type_text text
- quantity integer
- check_in date
- check_out date
- extra_bed boolean
- notes text
- created_at timestamptz

### files

- id uuid primary key
- related_type enum: booking, task, improvement
- related_id uuid
- file_type enum: passport, credit_card, hotel_confirmation, temporary_confirmation, cancellation_confirmation, task_attachment, other
- storage_path text
- uploaded_by uuid references users
- created_at timestamptz
- deleted_at timestamptz nullable
- delete_policy enum: retain, delete_on_booking_close, replace_previous

### tasks

- id uuid primary key
- title text
- description text
- status enum
- priority enum
- creator_id uuid references users
- due_at timestamptz nullable
- reminder_at timestamptz nullable
- is_public boolean
- created_at timestamptz
- completed_at timestamptz nullable

### task_assignees

- id uuid primary key
- task_id uuid references tasks
- user_id uuid references users
- status enum: assigned, accepted, completed

### improvements

- id uuid primary key
- creator_id uuid references users
- type enum: issue, suggestion, lesson
- title text
- description text
- status enum: submitted, under_review, approved, converted_to_task, closed
- converted_task_id uuid nullable
- created_at timestamptz

### timeline_events

- id uuid primary key
- case_type enum: booking, task, improvement
- case_id uuid
- actor_id uuid nullable references users
- event_type text
- description text
- metadata jsonb
- created_at timestamptz

### notifications

- id uuid primary key
- recipient_id uuid references users
- related_type enum
- related_id uuid
- priority enum
- title text
- body text
- is_read boolean
- is_resolved boolean
- created_at timestamptz
- read_at timestamptz nullable
- resolved_at timestamptz nullable

### automation_rules

- id uuid primary key
- name text
- trigger_type text
- condition jsonb
- action jsonb
- is_active boolean

## Storage Buckets

- booking-files
- sensitive-credit-card-files
- task-files

Credit-card bucket must have strict access and automatic deletion on booking close.

## Indexes

- booking_cases(booking_number)
- booking_cases(phone)
- booking_cases(guest_full_name)
- booking_cases(status)
- booking_cases(manager_id)
- booking_cases(booking_employee_id)
- booking_cases(current_owner_type)
- room_items(booking_case_id)
- timeline_events(case_type, case_id)
- notifications(recipient_id, is_resolved)
