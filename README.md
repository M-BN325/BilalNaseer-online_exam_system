# ExamHub — Online Examination System with AI Checking

A full-stack web application for online exams with AI-powered answer evaluation.

## Requirements

Before you begin, ensure you have the following installed on your system:
- **XAMPP** (or any server stack with Apache & MySQL/MariaDB)
  - PHP version 8.0 or higher is recommended.
- **Python** (version 3.8 or higher)
  - Must be added to your system PATH.
- **Composer** (optional, if you plan to extend PHP libraries)

## Tech Stack
- **Frontend**: HTML, CSS, JavaScript (Vanilla, no frameworks needed)
- **Backend**: PHP (Core, PDO, REST APIs)
- **Database**: MySQL
- **AI Module**: Python (`sentence-transformers` for semantic similarity, `scikit-learn` for TF-IDF fallback)
- **Server**: XAMPP (Apache + MySQL)

---

## How to Run (Step-by-Step Setup)

### 1. Place Files in XAMPP
Copy or clone the entire `exam_system` folder into your XAMPP `htdocs` directory:
```
C:\xampp\htdocs\exam_system\
```

### 2. Import Database
1. Start **Apache** and **MySQL** from your XAMPP Control Panel.
2. Open your browser and go to `http://localhost/phpmyadmin`.
3. Create a new database named `exam_system`.
4. Go to the **Import** tab and upload the file located at `database/schema.sql` (to create the tables).
5. (Optional) To add dummy data for testing, import `database/seed_dev.sql` next.

*Alternatively, you can run this in your terminal if you have MySQL CLI configured:*
```bash
mysql -u root -p < database/schema.sql
mysql -u root -p exam_system < database/seed_dev.sql
```

### 3. Configure the Environment File (`.env`)
In the root folder (`C:\xampp\htdocs\exam_system\`), open the `.env` file and configure it based on your setup:
```env
DB_HOST=localhost
DB_USER=root
DB_PASS=             # XAMPP default is empty. Add your password if you changed it.
DB_NAME=exam_system
ADMIN_SECRET=CHANGE_THIS_TO_A_STRONG_KEY
PYTHON_PATH=python   # If Python is in your PATH, 'python' is fine. Otherwise use the full path e.g., C:\Python311\python.exe
ALLOWED_ORIGIN=http://localhost
```

### 4. Install Python AI Dependencies
The AI-powered evaluation requires specific Python packages. Open your terminal or command prompt, navigate to the `ai_module` folder, and run:
```bash
cd C:\xampp\htdocs\exam_system\ai_module
pip install -r requirements.txt
```
*Note: This will install `sentence-transformers`, `scikit-learn`, and `numpy`.*

You can test if the AI module works by running:
```bash
python evaluate.py "{\"student_answer\": \"CPU is the brain of computer\", \"model_answer\": \"CPU processes all instructions\"}"
```

### 5. Access the Application
- Open your browser and navigate to:
  - **Home Page**: `http://localhost/exam_system/frontend/home.html`
  - **Login Page**: `http://localhost/exam_system/frontend/login.html`

---

## Test Credentials (Dev Only)

If you imported `seed_dev.sql`, you can test the system using these pre-configured accounts:

| Role    | Email                  | Password     |
|---------|------------------------|--------------|
| Admin   | admin@examhub.com      | password@123 |
| Teacher | teacher@examhub.com    | password@123 |
| Student | student@examhub.com    | password@123 |

---

## Project Structure

```
exam_system/
├── .env                        # Environment config (never commit!)
├── README.md
│
├── api/                        # REST API endpoints (PHP)
│   ├── config/
│   │   ├── db.php              # PDO singleton, CORS, session setup
│   │   └── session_guard.php   # Role-based access middleware
│   ├── auth/
│   │   ├── login.php           # POST: {email, password}
│   │   ├── register.php        # POST: {name, email, password, role, secret_key?}
│   │   ├── logout.php          # POST: destroys session
│   │   ├── check_session.php   # GET:  returns current user
│   │   ├── forgot_password.php # POST: {email} — generates reset token
│   │   └── reset_password.php  # POST: {token, new_password}
│   ├── exam/
│   │   ├── get_exams.php           # GET: list exams
│   │   ├── get_questions.php       # GET: ?exam_id=N
│   │   ├── start_exam.php          # POST: {exam_id} — starts timer
│   │   ├── submit_exam.php         # POST: {exam_id, answers[]}
│   │   └── get_student_dashboard.php # GET: student stats + exams
│   ├── results/
│   │   ├── get_results.php         # GET: student's own results
│   │   ├── get_feedback.php        # GET: ?submission_id=N
│   │   └── get_submission_detail.php # GET: ?id=N
│   ├── teacher/
│   │   ├── create_exam.php     # POST: {title, description, duration_min}
│   │   ├── add_question.php    # POST: {exam_id, question_text, ...}
│   │   ├── delete_exam.php     # POST: {exam_id}
│   │   ├── get_my_exam.php     # GET: teacher's exams + recent results
│   │   ├── get_stats.php       # GET: teacher dashboard stats
│   │   ├── get_submissions.php # GET: ?exam_id=N (optional)
│   │   └── override_marks.php  # POST: {answer_id, marks_awarded, feedback}
│   ├── admin/
│   │   ├── get_users.php           # GET: ?role=student|teacher|admin
│   │   ├── toggle_user.php         # POST: {user_id, action:enable|disable}
│   │   ├── create_exam.php         # POST: {title, description, duration_min}
│   │   ├── add_question.php        # POST: {exam_id, question_text, ...}
│   │   ├── delete_exam.php         # POST: {exam_id}
│   │   ├── delete_question.php     # POST: {question_id}
│   │   ├── toggle_exam.php         # POST: {exam_id, is_active:0|1}
│   │   ├── view_results.php        # GET: ?exam_id=N (optional)
│   │   └── get_dashboard_stats.php # GET: system-wide stats
│   └── ai/
│       └── check_answer.php    # Internal: called by submit_exam.php only
│
├── ai_module/
│   ├── evaluate.py             # Python NLP evaluator
│   └── requirements.txt        # sentence-transformers, scikit-learn, numpy
│
├── database/
│   ├── schema.sql              # Full DB schema — run first
│   └── seed_dev.sql            # Dev test data — run after schema
│
├── frontend/                   # Static HTML/CSS/JS
│   ├── login.html
│   ├── home.html
│   ├── teacher.html
│   ├── student.html
│   ├── student/dashboard.html
│   ├── admin/dashboard.html
│   ├── js/
│   │   ├── api.js              # Central API helper (include in every page)
│   │   └── login.js            # Login/register logic
│   └── css/
│
├── admin/
│   └── dashboard.php           # PHP-protected redirect for admin panel
│
├── middleware/
│   └── auth.php                # Generic auth guard (include at top of files)
│
└── uploads/                    # File uploads directory
```

---

## API Quick Reference

### Auth
| Method | Endpoint | Body |
|--------|----------|------|
| POST | `/api/auth/login.php` | `{email, password}` |
| POST | `/api/auth/register.php` | `{name, email, password, role, secret_key?}` |
| POST | `/api/auth/logout.php` | — |
| GET  | `/api/auth/check_session.php` | — |
| POST | `/api/auth/forgot_password.php` | `{email}` |
| POST | `/api/auth/reset_password.php` | `{token, new_password}` |

### Student
| Method | Endpoint | Params |
|--------|----------|--------|
| GET | `/api/exam/get_student_dashboard.php` | — |
| GET | `/api/exam/get_exams.php` | — |
| GET | `/api/exam/get_questions.php` | `?exam_id=N` |
| POST | `/api/exam/start_exam.php` | `{exam_id}` |
| POST | `/api/exam/submit_exam.php` | `{exam_id, answers:[{question_id, answer}]}` |
| GET | `/api/results/get_results.php` | — |
| GET | `/api/results/get_feedback.php` | `?submission_id=N` |

### Teacher
| Method | Endpoint | Body |
|--------|----------|------|
| GET  | `/api/teacher/get_stats.php` | — |
| GET  | `/api/teacher/get_my_exam.php` | — |
| GET  | `/api/teacher/get_submissions.php` | `?exam_id=N` |
| POST | `/api/teacher/create_exam.php` | `{title, description, duration_min}` |
| POST | `/api/teacher/add_question.php` | `{exam_id, question_text, question_type, correct_answer, marks, option_a..d?}` |
| POST | `/api/teacher/delete_exam.php` | `{exam_id}` |
| POST | `/api/teacher/override_marks.php` | `{answer_id, marks_awarded, feedback}` |

### Admin
| Method | Endpoint | Params/Body |
|--------|----------|-------------|
| GET  | `/api/admin/get_dashboard_stats.php` | — |
| GET  | `/api/admin/get_users.php` | `?role=student` |
| POST | `/api/admin/toggle_user.php` | `{user_id, action}` |
| POST | `/api/admin/create_exam.php` | `{title, description, duration_min}` |
| POST | `/api/admin/add_question.php` | `{exam_id, question_text, ...}` |
| POST | `/api/admin/delete_exam.php` | `{exam_id}` |
| POST | `/api/admin/delete_question.php` | `{question_id}` |
| POST | `/api/admin/toggle_exam.php` | `{exam_id, is_active}` |
| GET  | `/api/admin/view_results.php` | `?exam_id=N` |

---

## AI Evaluation

The system uses `ai_module/evaluate.py` for descriptive answers:

1. **Primary**: `sentence-transformers` (`all-MiniLM-L6-v2`) — semantic cosine similarity
2. **Fallback**: TF-IDF cosine similarity (used if sentence-transformers not installed)

The PHP file `api/ai/check_answer.php` calls the Python script via `proc_open` with a 30-second timeout. If the AI fails, the answer is flagged `needs_review = 1` and the teacher must manually grade it using `api/teacher/override_marks.php`.

---

## Security Features
- Passwords hashed with `password_hash(PASSWORD_BCRYPT)`
- All DB queries use PDO prepared statements
- Session fixation prevention (`session_regenerate_id`)
- `is_active` check on login (disabled accounts blocked)
- Role-based access on every API endpoint
- XSS protection via `htmlspecialchars()` in PHP views
- Path traversal protection in AI module
- Timer enforcement on exam submission (server-side check)
- Duplicate submission prevention
- Admin secret key required for admin registration
- DB transactions on multi-step operations
