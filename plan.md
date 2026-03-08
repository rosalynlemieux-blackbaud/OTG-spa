Build a full-stack hackathon management platform called **"Off the Grid"** that
allows organizations to run internal innovation hackathons. The platform supports
three user roles (**Participant**, **Judge**, **Admin**), idea submission and
judging workflows, team formation, and integration with **Blackbaud SKY API** for
OAuth authentication.
## Hackathon Management Platform - Complete Specification
---
### 1. Authentication & Authorization
#### 1.1 Dual Authentication
- **Email/Password**: Standard signup/login with email confirmation
- **Blackbaud SKY API OAuth 2.0**: SSO using Blackbaud institutional accounts
- OAuth flow: Authorization Code Grant
- Token endpoint: `https://oauth2.sky.blackbaud.com/token`
- Authorization endpoint: `https://app.blackbaud.com/oauth/authorize`
- Uses `Basic` auth header with base64-encoded `client
id:client
secret` for
_
_
token exchange
- Content-Type for token requests: `application/x-www-form-urlencoded`
- On successful Blackbaud auth, match/create user by email, generate a magic
link to sign in
- Fetch profile data from SKY API: `/constituent/v1/constituents/currentskyuser`
- Fetch merchant accounts from: `/payments/v1/paymentconfigurations`
(requires separate Payments API subscription key)
#### 1.2 Roles (stored in a `user_roles` table)
- **participant** (default for new users)
- **judge**
- **admin** (first user gets admin)
- Users can have multiple roles
- Role-based navigation: different sidebar menus per role
#### 1.3 User Profiles (`profiles` table)
Fields: `user
_id`, `name`, `email`, `avatar`, `department`, `location`, `skills[]`,
`interests[]`, `banned`, `banned_at`, `blackbaud_id`, `blackbaud_linked`,
`first
_name`, `last_name`, `title`, `phone`, `job_title`, `organization`,
`birthdate`, `environment_id`, `environment_name`, `legal_entity_id`,
`legal_entity_name`, `merchant_accounts` (JSON array)
- Profiles auto-created on signup via database trigger
- Blackbaud-linked profiles have name/email as read-only
- Banned users are signed out and shown a ban screen
---
### 2. Database Schema
#### Core Tables
| Table | Key Fields |
|-------|-----------|
| `hackathons` | name, description, logo_url, lede_image_url, registration_open,
submission
_deadline, judging_start, judging_end, rules (markdown), faq (JSON),
terms, swag (HTML) |
| `tracks` | name, tagline, description, icon, background_image_url, hackathon_id,
sort
_order |
| `awards` | name, description, icon, prize, background_image_url, hackathon_id,
track
_id, sort_order |
| `judging_criteria` | name, description, bullet_points (JSON), icon, max_score,
weight, hackathon_id, sort_order |
| `milestones` | title, date, description, is_completed, hackathon_id, sort_order |
| `ideas` | title, description, status (enum: draft/public/submitted/winner/archived),
author
_id, team_id, track_id, hackathon_id, tags[], attachments[], video_url,
repo_url, demo_url, votes, submitted_at, assigned_judge_ids[], award_ids[] |
| `teams` | name, description, image_url, leader_id, max_size, skills[] |
| `team_members` | team_id, user_id, joined_at |
| `team_join_requests` | team_id, user_id, message, status |
| `team_invites` | team_id, email, invited_by, token, status, needs_approval,
approved_by, expires_at |
| `comments` | idea_id, author_id, content, parent_id (for threading) |
| `idea_ratings` | idea_id, judge_id, scores (JSON: [{criterionId, score,
feedback}]), overall_feedback |
| `user_roles` | user_id, role (enum: participant/judge/admin) |
| `profiles` | (see section 1.3) |
#### Security
- Row-Level Security (RLS) on all tables
- `has
_role(user_id, role)` database function for policy checks
- Authenticated users can read most data; writes restricted by ownership/role
---
### 3. Pages & Features
#### 3.1 Auth Page (`/auth`)
- Branded login page with gradient background and decorative floating shapes
- "Continue with Blackbaud" button (primary, styled in Blackbaud blue `#004f91`)
- Email/password form with sign-in/sign-up toggle
- Auto-redirect if already authenticated
#### 3.2 Dashboard (`/`)
Role-specific dashboards:
**Participant Dashboard:**
- Hero section with hackathon title, description, lede image background, and
status badge
- "Spark an Idea" button (opens AI brainstorming dialog)
- Stats cards: My Ideas, My Teams, Total Teams, Participants
- Quick Actions panel with navigation links
- Event Timeline showing milestones with completion indicators
- Tracks section with icons/images and descriptions
- Judging Criteria cards
- Awards & Prizes section
- Trending Ideas (top 3 public ideas)
**Judge Dashboard:**
- Overview of assigned ideas to review
- Judging interface
**Admin Dashboard:**
- Platform-wide statistics
- Quick access to admin settings
#### 3.3 Ideas Gallery (`/ideas`)
- Search bar with text search across title, description, tags
- Filters: Status dropdown, Track dropdown
- Grid/List view toggle
- Tabs: All, My Ideas, Submitted, Winners
- Judges see additional "To Judge" tab showing assigned ideas
- "Spark an Idea" button and "Submit Idea" button
- Each idea shown as a card with title, description preview, status badge, vote
count, tags, track, author/team info
#### 3.4 Idea Detail (`/ideas/:id`)
- Full idea view with status badge, vote button, track label
- **Owner view**: Inline edit form with title, description, track, team, tags, video/
repo/demo URLs
- Save as Draft / Submit for Judging buttons
- Terms & Conditions checkbox required before submission
- **Non-owner view**: Read-only description, tags, author/team info, timeline,
resource links
- **Judge view** (if assigned): Scoring interface with sliders per criterion, per-
criterion feedback, overall feedback, weighted score calculation
- Comments section with threaded replies
- Shows all ratings summary for admins
#### 3.5 New Idea (`/ideas/new`)
- Form: Title, Description, Track (select), Team (select from user's teams or
"Individual"), Tags (comma-separated with suggestions), Video URL, Repo URL,
Demo URL
- Terms & Conditions checkbox
- Save as Draft / Submit for Judging
#### 3.6 Teams (`/teams`)
- Search teams by name, description, skills
- Create Team dialog: Name, Description, Skills (comma-separated)
- Team cards showing: name, description, leader, member count, skills, join/leave
actions
- Team join request workflow
#### 3.7 People (`/people`)
- Directory of all registered users
- Search by name, email, department
- Cards showing avatar, name, email, department, role badge, top 3 skills
#### 3.8 Winners (`/winners`)
- Animated hero section with confetti, floating orbs, trophy animation
- Winners grouped by Track with track icon/image
- Award badges on winning idea cards
- "Special Recognition" section for winners without a track
- Empty state: "Winners Coming Soon!" message
#### 3.9 FAQ & Rules (`/faq`)
- Rules section (rendered from markdown/HTML)
- FAQ accordion (question/answer pairs from hackathon config)
- Terms & Conditions section
#### 3.10 Swag (`/swag`)
- Renders HTML content from hackathon `swagInfo` field
- Empty state if not configured
#### 3.11 Analytics (`/analytics`) - Admin only
- Stats grid: Total Ideas, Teams, Participants, Judges
- Pie chart: Ideas by Status
- Bar chart: Team Sizes
#### 3.12 Profile (`/profile`)
Tabs: Profile, Avatar, Preferences
**Profile tab:**
- Basic info: Name, Email (read-only if Blackbaud-linked), Department, Location
- Skills management: Add/remove with autocomplete suggestions
- Interests management: Add/remove with autocomplete suggestions
- Save button
**Blackbaud Profile section** (if linked):
- Environment name & ID
- Legal Entity name & ID
- Title, Job Title, Organization, Phone, Birthday, Full Name from Blackbaud
- Merchant Accounts list: name, ID, currency, process mode (Test/Live), active
status
**Avatar tab:**
- DiceBear avatar generator with multiple styles (avataaars, bottts, personas, etc.)
- Preset seeds, custom seed input
- Custom URL option
**Preferences tab:**
- Dark mode toggle
#### 3.13 Admin Settings (`/admin`)
9 tabs: General, Content, Tracks, Criteria, Awards, Judges, Users, Winners
**General:** Edit hackathon title, description, max team size, logo, lede image.
Milestone management (CRUD with date, title, description, completion toggle)
**Content:** Rich text editor for Rules, Terms & Conditions, Swag info. FAQ
management (add/edit/remove Q&A pairs)
**Tracks:** CRUD tracks with name, tagline, description, icon (from icon picker),
image
**Criteria:** CRUD judging criteria with name, description, bullet points, icon, max
score, weight
**Awards:** CRUD awards with name, description, icon, image, prize text
**Judges:** Assign judges to submitted ideas. Search/filter ideas. Bulk judge
assignment. Shows aggregate scores per idea
**Users:** User management table with role assignment dropdown, ban/unban
toggle. Search users
**Winners:** Set idea status to "winner", assign awards to winning ideas
---
### 4. AI Feature: "Spark an Idea"
- Chat dialog with streaming AI responses
- System prompt guides brainstorming conversation
- After 2-3 exchanges, AI proposes a structured idea
- AI returns JSON block with `ready_
to
_submit`, `title`, `description`
- Auto-creates idea as draft and navigates to it
- Uses an AI gateway/LLM API (e.g., OpenAI, Gemini)
---
### 5. UI/UX Patterns
#### Layout
- Sticky header with: Logo/title, Role switcher dropdown, Dark mode toggle, User
menu (avatar, profile link, sign out)
- Left sidebar (hidden on mobile, hamburger menu): Role-specific navigation with
icons. Admin sidebar has collapsible sub-items for Settings tabs
- Mobile navigation: Sheet/drawer overlay
- Main content area: max-width constrained, responsive padding
#### Design System
- Dark mode support (class-based toggle on ``)
- CSS custom properties for theming (primary, secondary, accent, destructive,
warning, success, info)
- Gradient backgrounds for hero sections
- Card-based layouts with subtle shadows
- Badge components for status indicators
- Avatar with DiceBear fallback: `https://api.dicebear.com/7.x/{style}/svg?
seed={name}`
- Animations: fade-in on page load, confetti on winners page, pulse on deadlines
- Toast notifications for all user actions
#### Component Library (implement equivalents for your stack)
- Card, Button, Input, Textarea, Select, Checkbox, Switch
- Dialog/Modal, Sheet (mobile drawer), Accordion
- Tabs, Badge, Avatar, Tooltip, Dropdown Menu
- ScrollArea, Separator, Progress, Slider
- Rich Text Editor (for admin content editing)
- Tag Input with autocomplete suggestions
- Location Input with autocomplete
- Image Input (URL with preview)
- Data visualization: Pie Chart, Bar Chart
---
### 6. Blackbaud OAuth Flow (Server-Side)
```
1. Client calls /api/blackbaud-auth-start with { origin }
2. Server returns OAuth URL with state={nonce, origin}
3. User authorizes on Blackbaud
4. Blackbaud redirects to /api/blackbaud-callback?code=X&state=Y
5. Server exchanges code for token (POST https://oauth2.sky.blackbaud.com/
token)
- Authorization: Basic base64(client_
id:client
_secret)
- Content-Type: application/x-www-form-urlencoded
- Body: grant_type=authorization_
code&code=X&redirect
uri=Y
_
6. Server extracts user info from token response (email, name, environment,
legal_entity)
7. Server fetches SKY API profile: GET /constituent/v1/constituents/currentskyuser
8. Server fetches merchant accounts: GET /payments/v1/paymentconfigurations
- Uses separate Payments API subscription key
9. Server finds/creates user by email match
10. Server updates profile with all Blackbaud data
11. Server generates magic link and redirects user to app
```
---
### 7. Environment Variables / Secrets
- Database connection string
- Auth service URL and keys
- `BB
APPLICATION
ID` - Blackbaud OAuth client ID
_
_
- `BB
APPLICATION
SECRET` - Blackbaud OAuth client secret
_
_
- `BB
API
SUBSCRIPTION
_
_
_KEY` - Blackbaud SKY API subscription key
- `BB
PAYMENTS
API
SUBSCRIPTION
_
_
_
_KEY` - Blackbaud Payments API
subscription key
- AI/LLM API key for Spark an Idea feature
---
### 8. Key Business Rules
- First registered user automatically gets admin role
- Ideas can be: draft (private) -> public -> submitted (for judging) -> winner
- Only idea owners can edit their ideas
- Judges can only rate ideas assigned to them
- Judging scores are weighted by criterion weight
- Teams have a configurable max size
- Banned users are immediately signed out
- Blackbaud-linked profiles cannot edit name/email (synced from Blackbaud)
- Refresh tokens from Blackbaud are single-use (store the new one on each
refresh)