# campus-radar- CampusRadar — Conversation Handoff / Change Log
Version: 1.0

## 1. Project
App name: CampusRadar
Product: Student-focused college discovery, admission planning, college prediction, comparison, scholarship and application-tracking platform.

Core promise:
“What can I get?” → “Which colleges fit me?” → “How do they compare?” → “What will it cost?” → “Which scholarships can I get?” → “What should I do next?”

## 2. Current Development Decision
Continue enhancing the existing Remuse/CampusRadar app. Do NOT rebuild the entire app.

The user is concerned that Google AI Studio sometimes does not implement large code changes precisely. Therefore use a one-feature-at-a-time workflow:

Existing feature → inspect → enhance → test → regression check → next feature.

Avoid giant prompts that redesign the entire application.

## 3. Existing Project
The user uploaded an existing CampusRadar Android project ZIP. It was identified as an Android project using:
- Kotlin
- Jetpack Compose
- MainActivity
- Compose screens/components
- Theme/colors/typography
- College data/models
- Repository layer
- Gemini service
- Localization
- Android manifest
- Gradle/build configuration

The user prefers continuing the existing Remuse/CampusRadar app rather than moving to another platform.

Do not assume exact current code state without inspecting the latest project.

## 4. Product Problem
Students struggle with:
- finding suitable colleges
- understanding entrance exams
- estimating admission chances
- checking cutoffs
- comparing colleges
- finding scholarships
- understanding reservation/category effects
- checking fees and placements
- tracking applications/deadlines
- deciding what to do next

CampusRadar should unify these workflows.

## 5. Product Goals
1. Simplify college selection.
2. Provide personalized, data-driven recommendations.
3. Help students compare colleges objectively.
4. Help students understand admission possibilities.
5. Surface relevant scholarships.
6. Track admission tasks/deadlines.
7. Encourage useful engagement.
8. Provide trustworthy student guidance.

## 6. Product Principle
Prioritize accuracy, clarity and usefulness over adding features.

Before adding anything ask:
“Does this genuinely help a student decide what college to pursue or what to do next?”

If not, do not add it just for visual complexity.

## 7. Main Features
- Authentication
- Profile
- Home
- College Search
- College Details
- College Predictor
- Entrance Exams
- Compare
- Saved/Shortlisted/Target Colleges
- Scholarships
- Google Maps / nearby colleges
- Admission/Application Tracker
- Notifications
- Daily Streak
- Streak Ranks/Milestones
- AI Counselor
- Settings
- Privacy/Security
- Terms/Policy/Help
- Account management

## 8. Recommended Feature Order
1. Authentication
2. Profile
3. Home
4. College Predictor
5. College Search
6. College Details
7. Compare
8. Entrance Exams
9. Scholarships
10. Maps
11. Admission Tracker
12. Notifications
13. Daily Streak/Ranks
14. AI Counselor
15. Settings
16. Security, policies and complete QA

## 9. Current First Feature: Authentication
Support:
- Google sign-in
- Email/password
- Mobile number
- OTP
- New account
- Existing account
- Guest mode
- Logout
- Session persistence
- Loading/error states

Authentication states:
1. Logged out
2. Guest
3. Authentication in progress
4. OTP verification required
5. Authenticated

Rules:
- Do not fake authentication.
- Do not hardcode OTPs.
- Do not hardcode successful login.
- Do not log passwords or OTPs.
- Do not expose tokens.
- Do not create duplicate authentication screens/routes/services.
- Reuse the existing authentication architecture.

Returning authenticated users should not unnecessarily see login/signup.

Guest mode must be clearly different from authenticated state.

Logout clears the session but does not delete server-side user data.

## 10. Authentication UI Reference
A generated reference image was created showing:
- CampusRadar welcome/login
- Google login
- Email login
- Mobile login
- OTP verification
- Create account
- Login success
- Guest/login choice
- Profile

The visual direction is polished, student-focused, modern, purple/indigo based.

The image is a reference only. Do not replace the whole app theme without approval.

If needed in a new chat, the user should upload the image again.
Previous generated filename:
a_clean_dark_mode_ui_design_showcase_image_with_mu.png

## 11. Previous Known UI Errors

### Profile
- Profile Strength 100% was previously positioned incorrectly.
- Camera action was not working.
- Edit Profile was not working.
- Profile information was unnecessarily split across pages.

### Settings
Previously:
- Icons/actions were not working.
- App Language was not working.
- Theme controls were not reliably functional.
- Logged-in users were incorrectly shown guest/sign-in states.
- Settings items behaved like partial/half-page sections instead of proper full mobile screens.
- Guest and authenticated states were mixed.

### Tracker
- “VJTI Mumbai / Application Form → In Progress” had teal text but an orange progress bar.
- Same semantic status must use one consistent color.
- “Documents” lacked status-color treatment.
- Status treatment must be consistent across the app.

### Scholarships
- “Eligible” was green.
- “Check” used primary purple, which is also the CTA color.
- This makes a status badge look like a button.
- Use distinct semantic status colors.

### Bottom Navigation
An earlier design had 8 items:
Search, Predictor, Compare, Saved, Exams, Scholarships, Tracker, Profile.

That is too many for a practical mobile bottom tab bar.

Keep primary navigation compact. Put secondary features under appropriate screens.

## 12. Recommended Status Color System
- Success / Eligible / Completed = Green
- In Progress = Orange/Amber
- Pending = Yellow/Amber
- Action Required / Check = Neutral or distinct informational color, NOT primary CTA purple
- Error / Failed = Red
- Locked = Gray
- Primary purple = CTA/action/active navigation, not a status

Never use the same color to mean both “tap this” and “this is the current status.”

## 13. Navigation Principle
Avoid an 8-item bottom navigation.

A compact primary navigation could contain:
- Home
- Search
- Compare or Predictor
- Saved
- Profile

Secondary areas such as Exams, Scholarships, Tracker, Streak and Settings can be accessed contextually.

Do not change existing routes blindly.

## 14. College Predictor
Use the name:
COLLEGE PREDICTOR
(not “AI Predictor”)

Eventually consider:
- Entrance exam
- Percentile/score
- Board marks
- Category/reservation
- Home state/location
- Preferred branch
- College location
- Historical cutoff data
- Round/seat information

Classify:
- Dream
- Target
- Safety

Explain why a college is classified.

Never guarantee admission. Use wording such as:
- Estimated chance
- Historical range
- Based on previous cutoff trends
- Final admission depends on official counselling/seat availability

## 15. Student-First Questions
A student should be able to answer:
1. What entrance exams can I take?
2. What is my eligibility?
3. What colleges can I realistically get?
4. Which branches can I get?
5. Where are those colleges?
6. What are the fees?
7. Which scholarships could I receive?
8. How does reservation/category affect me?
9. Which alternatives are better?
10. What should I apply for first?
11. What deadlines are coming?
12. What documents are needed?
13. What should I do next?

## 16. Data Accuracy
Do not invent:
- Cutoffs
- Fees
- Scholarship eligibility
- Exam dates
- Placement statistics
- Seat information
- Admission rules

Distinguish:
- Official data
- Verified third-party data
- Historical data
- Estimates/predictions

Use source/date metadata where possible.

## 17. PRD → TRD
TRD should be based on PRD.

PRD defines:
- What
- Why
- User needs
- Goals
- Features

TRD defines:
- How it is technically implemented
- Architecture
- Data model
- APIs
- Authentication
- Storage
- Backend
- Security
- Testing
- Deployment

Process:
PRD → TRD → App Flow → UI/UX → Architecture → Implementation → Testing

## 18. Gamification
Daily Streak and Ranks were discussed.

Milestones:
- Bronze Explorer — 3 days
- Silver Scholar — 7 days
- Gold Navigator — 14 days
- Platinum Pioneer — 30 days
- Diamond Visionary — 50 days
- Centurion Legend — 100 days

Reward meaningful actions, such as:
- viewing a college
- comparing colleges
- completing profile
- checking scholarships
- checking exam deadlines
- updating tracker
- completing admission tasks

Avoid fake activity.

## 19. Mockup Data
Examples frequently used:
- COEP, Pune
- VJTI, Mumbai
- SPIT, Mumbai
- PCCOE, Pune
- MIT-WPU, Pune
- IIT Bombay

These are demo/reference values unless connected to verified data.

Example mockup profile values were also demo data. Do not assume they are real user data.

## 20. Screens Discussed
- Splash/Onboarding
- Home
- Search Colleges
- Profile
- Stats/Academic Profile
- Target Colleges
- College Details
- Compare
- College Predictor
- Daily Streak
- Streak & Ranks
- App & Account Settings
- Authentication

Avoid unnecessary screen fragmentation.

## 21. Mobile Requirements
Design primarily for Android phone screens:
- touch-friendly controls
- safe areas
- responsive vertical scrolling
- no desktop-only assumptions
- full-screen secondary pages
- compact bottom navigation
- accessible text
- loading/error/empty states

Do not squeeze desktop layouts into mobile.

## 22. AI Coding Prompt Rules
For every coding request:
1. State the ONE feature.
2. State what must NOT be touched.
3. Tell the tool to inspect existing code first.
4. Reuse existing components.
5. Do not create duplicates.
6. Preserve navigation and data.
7. Compile/test.
8. Report changed files.
9. Do not claim completion if something is simulated or broken.

Preferred structure:
FEATURE → SCOPE → PRESERVATION → IMPLEMENTATION → ERROR HANDLING → TESTING → REPORT

Avoid giant “redesign everything” prompts.

## 23. Error-Minimization Strategy
For each feature:
1. Inspect current implementation.
2. Make small changes.
3. Use a reference screenshot/image.
4. Explicitly state non-goals.
5. Compile.
6. Manually test.
7. Regression test.
8. Check UI consistency.
9. Check state/persistence.
10. Only then move to the next feature.

## 24. User Communication Preferences
The user prefers:
- clear practical explanations
- Hinglish/Hindi for simple explanations when useful
- English for technical prompts
- copyable prompts in code blocks
- one change at a time
- visual reference images
- direct recommendations
- minimal unnecessary alternatives

## 25. Current Conversation Status
Most recent decision:
- Continue the existing Remuse/CampusRadar app.
- Do not rebuild from scratch.
- Enhance one feature at a time.
- Google AI Studio is not trusted for huge whole-app changes.
- Authentication is the first feature.
- An authentication implementation prompt has already been prepared.
- An authentication reference image has been generated.

## 26. Next Action
When continuing:
1. Inspect the latest project if available.
2. Determine the current authentication implementation state.
3. Refine the authentication prompt against the actual codebase.
4. Use the authentication reference image.
5. Implement/test Authentication only.
6. After successful verification, move to Profile.

Do not ask the user to repeat the entire project history.

## 27. Quality/Safety
Because CampusRadar provides educational/admission guidance:
- Label predictions as estimates.
- Encourage checking official admission/counselling sources.
- Never guarantee admission.
- Avoid misleading scholarship claims.
- Protect student data.
- Provide privacy controls and account/data deletion.
- Secure authentication credentials.

## 28. Final Product Philosophy
CampusRadar should become:

Reliable first.
Useful second.
Beautiful third.

The final app should be:
- professional
- student-first
- fast
- accurate
- trustworthy
- consistent
- easy to navigate
- data-driven
- production-ready

The goal is not to generate the most screens.

The goal is to help a student confidently understand:

“What can I get, where can I go, what will it cost, what scholarships can I receive, what should I apply for, and what should I do next?”