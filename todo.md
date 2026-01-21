# Survey System Development Plan

## Design Guidelines

### Design References
- **Typeform.com**: Clean survey interface, smooth transitions
- **Google Forms**: Simple, intuitive form builder
- **SurveyMonkey**: Professional dashboard and analytics
- **Style**: Modern Professional + Clean Interface + Data-Driven

### Color Palette
- Primary: #2563EB (Blue - trust and professionalism)
- Secondary: #F8FAFC (Light Gray - background)
- Accent: #10B981 (Green - success states)
- Warning: #F59E0B (Orange - pending/warnings)
- Danger: #EF4444 (Red - errors/blocked)
- Text: #1E293B (Dark Slate), #64748B (Gray - secondary text)

### Typography
- Heading1: Inter font-weight 700 (32px)
- Heading2: Inter font-weight 600 (24px)
- Heading3: Inter font-weight 600 (20px)
- Body/Normal: Inter font-weight 400 (14px)
- Body/Emphasis: Inter font-weight 600 (14px)
- Navigation: Inter font-weight 500 (14px)

### Key Component Styles
- **Buttons**: Primary blue (#2563EB), white text, 6px rounded, hover: darken 10%
- **Cards**: White background, subtle shadow, 8px rounded, border #E2E8F0
- **Forms**: Clean inputs with border, focus: blue accent ring
- **Tables**: Striped rows, hover highlight, sortable headers

### Layout & Spacing
- Dashboard: Sidebar navigation (240px) + main content area
- Content padding: 24px
- Card spacing: 16px gaps
- Form spacing: 20px between fields

### Images to Generate
1. **dashboard-hero.jpg** - Modern dashboard interface with analytics charts (Style: professional, clean)
2. **survey-icon.svg** - Survey/questionnaire icon for branding (Style: minimalist, blue theme)
3. **analytics-background.jpg** - Subtle background pattern for reports section (Style: abstract, light)
4. **email-icon.svg** - Email distribution icon (Style: line art, professional)

---

## Development Tasks

### Phase 1: Backend Setup (Supabase)
1. **Install Supabase Dependencies**
   - Run: `pnpm install @supabase/supabase-js`

2. **Database Schema Creation**
   - Create tables: users, surveys, questions, survey_recipients, responses, user_permissions
   - Setup Row Level Security policies
   - Create indexes for performance

3. **Edge Functions**
   - `app_14c63_send_survey_email`: Send survey invitation emails via SMTP
   - `app_14c63_check_survey_access`: Validate survey access and expiration
   - `app_14c63_submit_response`: Collect and validate survey responses

### Phase 2: Authentication & Authorization
4. **Login Page** (`src/pages/Login.tsx`)
   - Email/password authentication
   - Role-based redirect after login

5. **Auth Context** (`src/contexts/AuthContext.tsx`)
   - Manage user session and permissions
   - Provide auth state to components

6. **Protected Routes** (`src/components/ProtectedRoute.tsx`)
   - Route guards based on user roles
   - Redirect unauthorized users

### Phase 3: Core Components
7. **Layout Components**
   - `src/components/layout/Sidebar.tsx`: Navigation sidebar
   - `src/components/layout/Header.tsx`: Top header with user menu
   - `src/components/layout/DashboardLayout.tsx`: Main layout wrapper

8. **Survey Components**
   - `src/components/survey/SurveyCard.tsx`: Survey list item
   - `src/components/survey/QuestionEditor.tsx`: Question builder
   - `src/components/survey/ResponseTypeSelector.tsx`: Question type picker

### Phase 4: Main Pages
9. **Dashboard** (`src/pages/Dashboard.tsx`)
   - Overview statistics
   - Recent surveys
   - Quick actions

10. **Survey Management** (`src/pages/Surveys.tsx`)
    - List all surveys with filters by category
    - Create/edit/delete surveys
    - Survey status indicators

11. **Survey Designer** (`src/pages/SurveyDesigner.tsx`)
    - Drag-and-drop question builder
    - Question type selection (text, multiple choice, rating, etc.)
    - Preview mode
    - Save as draft or activate

12. **Import Questions** (`src/pages/ImportQuestions.tsx`)
    - File upload (CSV/JSON)
    - Parse and validate questions
    - Add to survey

13. **Email List Management** (`src/pages/EmailLists.tsx`)
    - Upload CSV with email addresses
    - Manage recipient lists
    - Assign lists to surveys

14. **Survey Distribution** (`src/pages/Distribution.tsx`)
    - Select recipients
    - Generate unique links
    - Send email invitations
    - Set expiration date/time

15. **Response Tracking** (`src/pages/Responses.tsx`)
    - View all responses for a survey
    - Filter by date, user, completion status
    - Real-time progress indicators

16. **Reports & Analytics** (`src/pages/Reports.tsx`)
    - Summary statistics by category
    - Per-person response reports
    - Charts and visualizations
    - Export to CSV/Excel

17. **Admin Panel** (`src/pages/Admin.tsx`)
    - User management
    - Permission assignment (Admin, Viewer, Editor, Respondent)
    - System settings

18. **Survey Fill Page** (`src/pages/FillSurvey.tsx`)
    - Public page accessible via unique link
    - Validate access token and expiration
    - Submit responses
    - Thank you confirmation

### Phase 5: Utilities & Services
19. **Supabase Client** (`src/lib/supabase.ts`)
    - Initialize Supabase client
    - Export for use across app

20. **API Services** (`src/services/`)
    - `surveyService.ts`: CRUD operations for surveys
    - `responseService.ts`: Handle response submission
    - `emailService.ts`: Trigger email sending
    - `reportService.ts`: Generate reports and exports

21. **Utilities** (`src/lib/utils.ts`)
    - Date formatting
    - CSV parsing/generation
    - Validation helpers

### Phase 6: Routing & Integration
22. **App Router** (`src/App.tsx`)
    - Setup all routes with React Router
    - Apply protected routes
    - Handle 404 pages

23. **Update Index** (`src/pages/Index.tsx`)
    - Redirect to login or dashboard based on auth state

24. **Update HTML Title** (`index.html`)
    - Change title to "Survey System"

### Phase 7: Testing & Deployment
25. **Run Lint & Build**
    - Execute: `pnpm run lint && pnpm run build`
    - Fix any errors

26. **Final Testing**
    - Test all user roles
    - Verify email sending
    - Check survey expiration
    - Validate report exports

---

## Database Schema

### Tables
- **app_14c63_surveys**: id, title, description, category, status, created_by, created_at, expires_at
- **app_14c63_questions**: id, survey_id, question_text, question_type, options, order, required
- **app_14c63_survey_recipients**: id, survey_id, email, unique_token, sent_at, completed_at, status
- **app_14c63_responses**: id, survey_id, recipient_id, question_id, answer, submitted_at
- **app_14c63_user_permissions**: id, user_id, role, created_at

### Categories
- General (Ogólna)
- HR (Kadrowa)
- Operations (Operacyjna)
- Marketing (Marketingowa)

### User Roles
- Admin: Full system access
- Viewer: Read-only access
- Editor: Can create/edit surveys only
- Respondent: Can only fill surveys

---

## Implementation Notes
- Use Supabase for backend (auth, database, email sending)
- Implement real-time updates for response tracking
- Ensure proper RLS policies for data security
- Use TypeScript for type safety
- Follow React best practices with hooks and context
- Implement proper error handling and loading states