# AI usage for MiniLMS

We used AI assistants as helpers. Every entry lists what we asked, what we kept, and how we checked it. Team members reviewed all code before merging, and the final grades and demo are our own work.

### Entry 1: Search and the manager admin panel

- **Tool:** OpenAI Codex
- **Prompt:** Draft a Django search over news, assignments, video lessons, and course materials, and a manager-only admin panel with a certificate review queue.
- **Result:** A search view and a panel view with querysets and templates.
- **Checked by:** Ran the Django tests for cross-course access (`test_search_only_returns_visible_news_and_course_content`, `test_admin_panel_is_manager_only_and_review_updates_queue`) and opened both pages as a student, teacher, and manager.
- **Changed/rejected:** We made search reuse the course and news permission rules instead of the AI's unfiltered querysets, and restricted the panel to the `Manager` role.

### Entry 2: Test scenarios and the test report

- **Tool:** OpenAI Codex
- **Prompt:** Suggest acceptance test scenarios for video locking, assignment reviews, and file privacy, and a table layout for the test report.
- **Result:** A list of scenarios and a draft report structure.
- **Checked by:** Wrote and ran the tests ourselves against PostgreSQL and compared every report row with the real test output in `docs/test-results.txt`.
- **Changed/rejected:** Removed scenarios that duplicated existing tests and rewrote the expected results to match the actual HTTP status codes.

### Entry 3: 15-week courses with midterm and endterm points

- **Tool:** Claude
- **Prompt:** Reduce each course to 15 weekly lessons, make week 8 the midterm and week 15 the endterm, give the other weeks equal whole-number points, and let the teacher grade the exam weeks directly.
- **Result:** A `Lesson.kind` field, migration `0009_fifteen_week_grading`, grading limits in `academics.py`, a new demo seed, and updated grade pages and API validation.
- **Checked by:** Read the migration and model diff line by line, ran `manage.py makemigrations --check`, `manage.py migrate`, and `manage.py test --noinput`, and graded a weekly lesson and the midterm as `teacher`.
- **Changed/rejected:** Kept midterm and endterm scores on the enrollment (one source of truth for the lesson page and Final course grades) instead of storing them twice. Rejected an idea to drop assignments and videos from the 100-point plan.

### Entry 4: Navigation, attendance, and search placement

- **Tool:** Claude
- **Prompt:** Stop attendance and check-in from opening a lesson automatically, remove manual lesson creation, make the journal lesson filter work, and move search into the dashboard with a hover hint.
- **Result:** Updated views, the course/lesson selector, a lesson switch (Attendance / Check-in / Grades), and dashboard search with a redirect from `/search/`.
- **Checked by:** Ran the updated tests (`test_sections_wait_for_the_teacher_to_choose_a_lesson`, `test_choosing_a_lesson_shows_only_that_lesson`, `test_search_only_returns_visible_news_and_course_content`) and clicked through each page as teacher and student.
- **Changed/rejected:** Kept the date jump on the attendance page because teachers asked for it; rejected removing the old `/search/` URL so existing links still work.

### Entry 5: Navy day/night design, profile tabs, and GPA trend

- **Tool:** Claude
- **Prompt:** Replace the green design with a navy day/night theme like the KBTU portal, use the KZ Unbounded font, replace the cat avatar with a neutral user icon, redesign the profile with tabs (information, personal data, fluorography, submission history), and add a GPA trend to the transcript.
- **Result:** A new `style.css`, base layout with grouped navigation, profile and settings templates, a GPA trend partial, and Kazakh and Russian translations for the new text.
- **Checked by:** Compared light and dark screenshots with the KBTU portal, checked the pages at 1440 px and 390 px wide, verified the GPA numbers by hand for one student, and ran the Chrome browser tests.
- **Changed/rejected:** Used KZ Unbounded only for headings and numbers because body text in that font was hard to read; rejected "Security" and "2FA" buttons on the profile because the app has no such features.

### Entry 6: Grader feedback (secrets, README, Git hygiene)

- **Tool:** Claude
- **Prompt:** Apply the grader's feedback: no hard-coded passwords in tests, a Features table in the README, this AI usage format, and a Windows start script.
- **Result:** Tests now use `TEST_PASSWORD = token_urlsafe(12)`, the README has a 10-row Features table, and `start.ps1` mirrors `start.sh`.
- **Checked by:** Ran `git grep -nEi '(password|secret|token|api_key)[a-z_]*\s*[:=]\s*["'][^"']+["']' -- . ':!.env.example'` (empty result) and started the app on Windows with `start.ps1`.
- **Changed/rejected:** Kept `.env.example` with empty values only; real values are generated locally by `seed/configure_demo.py`.
