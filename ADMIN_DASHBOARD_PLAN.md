# Dr. Alok Academy — Web Admin Dashboard Blueprint

Administrative features are **intentionally kept separate** from the student mobile application to protect role isolation and minimize attack surface.

## Recommended Stack
- **Frontend:** Next.js / React + Tailwind CSS (or Flutter Web in a separate repo)
- **Backend:** Same Supabase PostgreSQL project (`supabase/schema.sql`) with strict RLS enforcing `current_user_role() = 'admin'` (or `'instructor'` where scoped)
- **Media Storage:** Supabase Storage private buckets (signed URLs) or Cloudflare Stream / Mux for adaptive HLS video

## Modules & Database Mapping
| Admin Module | Primary Supabase Tables |
|---|---|
| Manage Students | `profiles`, `enrollments` |
| Manage Courses & Curriculum | `course_categories`, `courses`, `course_modules`, `lessons` |
| Manage Instructors | `instructors` |
| Study Materials & Current Affairs | `study_materials` |
| Mock Tests & Question Bank | `mock_tests`, `questions`, `test_attempts` |
| Live Class Scheduling | `live_classes` |
| Purchases, Coupons & Payments | `purchases`, `payments`, `coupons` |
| Broadcast Notifications | `notifications` + FCM HTTP v1 server sender |
| Student Analytics | Read views over `test_attempts`, `enrollments`, `purchases` |

## Security Rules
1. Require Multi-Factor Authentication (MFA) for all `admin` accounts.
2. Never expose `SUPABASE_SERVICE_ROLE_KEY` or `RAZORPAY_KEY_SECRET` to any browser or mobile client.
3. Log every administrative price change, manual enrollment, and refund in an audit table.
