# Data Model

## Overview

The Journey 7 MVP centers on user-authored events that roll up into weekly summaries, with supporting entities for consent management, sharing artifacts, analytics, and (future) iOS journaling suggestions. Storage targets Firebase Firestore (structured data) and Firebase Storage (media assets), with select data cached locally for offline support.

## Entities

### User
- **Fields**
  - `id: string (UUID)` — Firestore document ID and analytics hash basis
  - `platform_profile: object` — device platform (`android`/`ios`), app version, timezone offset
  - `consent_version: string` — last accepted privacy policy version
  - `consented_at: timestamp`
  - `created_at: timestamp`
  - `updated_at: timestamp`
- **Relationships**: Owns many `Week`, `Event`, `DataConsent`, `AnalyticsData`, `ShareCard`
- **Validation**: `platform_profile.timezone` must be valid IANA identifier; consent info required before feature access

### Event
- **Fields**
  - `id: string (UUID)`
  - `user_id: string`
  - `week_id: string`
  - `title: string (<=24 chars)`
  - `summary: string (<=120 chars)`
  - `normalized_date: string (YYYY-MM-DD)`
  - `topics: array<string>` (1-4 entries)
  - `illustration_url: string` (Firebase Storage path)
  - `preview_version: int` — incremented after edits to trigger regeneration if needed
  - `original_text: string` (encrypted when stored)
  - `original_images: array<string>` (storage paths, encrypted metadata)
  - `sync_status: enum` (`pending`, `synced`, `failed`)
  - `created_at: timestamp`
  - `updated_at: timestamp`
- **Relationships**: Belongs to `User` and `Week`; produced from one `EventPreview`; may yield many `ShareCard`
- **Validation**: `summary` and `title` sanitized for profanity; `topics` restricted to controlled vocabulary; `original_images` length ≤ 9

### EventPreview
- **Fields**
  - `id: string (UUID)`
  - `user_id: string`
  - `extracted_title: string`
  - `extracted_summary: string`
  - `extracted_date: string (YYYY-MM-DD)`
  - `extracted_topics: array<string>`
  - `is_valid: bool`
  - `model_latency_ms: int`
  - `created_at: timestamp`
- **Relationships**: Transitions to `Event` upon user confirmation
- **Validation**: Auto-expire after 24h; `is_valid=false` triggers “重新输入” UX

### Week
- **Fields**
  - `id: string (UUID)`
  - `user_id: string`
  - `start_date: string (YYYY-MM-DD)`
  - `end_date: string (YYYY-MM-DD)`
  - `events_count: int`
  - `recorded_days: int`
  - `is_closed: bool`
  - `summary_text: string (150-200 chars)`
  - `badge_url: string`
  - `summary_generated_at: timestamp`
  - `created_at: timestamp`
  - `updated_at: timestamp`
- **Relationships**: Has many `Event`; may have one `ShareCard` of type `WEEK_CARD`
- **Validation**: `start_date` Monday; `end_date` Sunday; `summary_text` present when `is_closed=true`

### DataConsent
- **Fields**
  - `id: string (UUID)`
  - `user_id: string`
  - `version: string`
  - `consented: bool`
  - `consented_at: timestamp`
  - `revoked_at: timestamp?`
- **Relationships**: Belongs to `User`
- **Validation**: Exactly one active consent per user; revocation disables synced operations until renewed

### AnalyticsData
- **Fields**
  - `id: string (UUID)`
  - `user_hash: string (SHA-256)`
  - `week_number: string (ISO week)`
  - `week_records: int`
  - `topic_distribution: map<string,int>`
  - `avg_session_time_sec: int`
  - `reported_at: timestamp`
- **Relationships**: Aggregated per user-week; no direct foreign key to protect privacy
- **Validation**: Derived server-side; `topic_distribution` totals must equal `week_records`

### ShareCard
- **Fields**
  - `id: string (UUID)`
  - `user_id: string`
  - `type: enum('EVENT_CARD','WEEK_CARD')`
  - `source_id: string` (event or week)
  - `image_url: string`
  - `dimensions: string` (e.g., `1080x1350`)
  - `watermark_enabled: bool`
  - `created_at: timestamp`
- **Relationships**: Belongs to `User`; references either `Event` or `Week`
- **Validation**: `watermark_enabled` enforced true for MVP

### JournalingSuggestion (iOS optional)
- **Fields**
  - `id: string (UUID)`
  - `user_id: string`
  - `suggestion_type: enum('PHOTO','WORKOUT','LOCATION','OTHER')`
  - `content_payload: object` (Apple suggestion data)
  - `metadata: object` (timestamp, location)
  - `selected_at: timestamp`
- **Relationships**: Optional bridge to `Event` when user accepts suggestion
- **Validation**: iOS-only, stored locally unless user confirms; purged after 7 days if unused

## Derived Views

- **WeeklyProgress View**: Aggregates `events_count` per weekday, drives 7-segment progress UI.
- **PendingSync Queue**: Local device table containing serialized `Event` drafts with status for offline mode.
- **ContentModeration Log**: Server-side record correlating moderation outcomes with `EventPreview` IDs for auditability.

## State Transitions

1. **Capture Flow**: Raw input → `EventPreview` (AI extract) → confirmation → `Event` persisted → queue illustration job → update `Week` counters.
2. **Weekly Closure**: `Week` pending → AI summary + badge generation → set `is_closed=true` → optional `ShareCard` generation.
3. **Deletion**: User deletes `Event` → mark `Event` + media for soft delete → enqueue hard delete job (30 days) → adjust `Week` aggregates.
