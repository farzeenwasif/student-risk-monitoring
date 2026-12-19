# Student Risk Monitoring & Intervention

A Streamlit app using Python, Pandas, and PostgreSQL (including Neon). The project contains no demo mode or fictional sample students. Each student has an individual profile that brings together academic history, current screening results, and intervention history.

## Set up locally

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   On macOS/Linux, activate with `source .venv/bin/activate`.

3. Install dependencies and create your private settings file:

   ```bash
   python -m pip install -r requirements.txt
   ```

   Copy `.env.example` to `.env`, then set `DATABASE_URL` in `.env` or as a top-level setting in `.streamlit/secrets.toml`. In a hosted app, add it through the host's private environment settings. Never commit the connection string.

4. Set `admin_emails` and a strong `bootstrap_admin_password` in your private `.streamlit/secrets.toml` file. Use the same email address for the initial admin account. Never commit this file. On first startup, the app adds the admin account and stores a salted password hash in Neon. After the first successful sign-in, remove `bootstrap_admin_password` from private settings. Admins can add staff accounts and reset passwords on the app's **User management** page.
5. Start the app:

   ```bash
   streamlit run app.py
   ```

The app needs a PostgreSQL connection to sign in and open the staff workspace. The public homepage and privacy notice can be viewed without an account. It creates or updates its schema on startup, including the password-hash column, and never seeds student records.

## Use Neon PostgreSQL

Create a Neon project and database branch, then copy its pooled connection string into `DATABASE_URL` in your private `.env` file. For deployment, set `DATABASE_URL` in the host's private environment settings, not in the repository. Neon documents its Free plan for prototypes and side projects; it currently includes 1 GB of storage and 100 compute-hours per project per month, with compute scaling to zero after inactivity. Review current [Neon plan limits](https://neon.com/docs/introduction/plans) before relying on it.

Neon is technically suitable for a student project database, but a free tier is not automatically approved for real student records. Get the school/district's approval for the provider, account owner, data region, retention, backup, and access policy before connecting identifiable information. Do not assume a personal Neon account meets your school's legal or security requirements.

## Protect student information

This is an assignment prototype, not a reviewed production system. Do not enter real records until the school or district approves the app, database, hosting, and authorized-user list. Confirm applicable privacy rules with the school and your local jurisdiction.

The app uses its own email-and-password sign-in and checks active accounts in the Neon `app_users` table. Passwords are stored as salted PBKDF2 hashes; repeated failed attempts temporarily lock that email. Admins can add users, assign Admin or Staff roles, and reset passwords. Staff access is not restricted by student; the app does not yet provide multi-factor authentication, self-service password recovery, or audit logging. A sign-in screen by itself does not make the app secure or compliant.

Have the school’s IT team review and approve the custom password sign-in, app host, and database before any live use. Keep database credentials in private environment settings. Use a dedicated database role with only the required permissions. Protect backups and restrict database network access where possible. Add multi-factor authentication, audit logging, retention/deletion controls, backup/recovery, and an institutional security review before live use.

## Pages

- **Dashboard:** roster totals, risk distribution, and students who may need follow-up.
- **Student directory:** search/filter students, create profiles, and open individual records.
- **Student profile:** student details, academic trends, risk history, interventions, notes, and record entry.
- **Risk analysis:** latest score and its visible indicators.
- **Interventions:** plan supportive next steps and track their status.
- **Import & export:** import academic records from CSV and export a roster snapshot.

## Academic CSV format

Required columns: `student_code`, `record_date`, `attendance_pct`, `average_grade`, `missing_assignments`. Optional columns: `term`, `teacher_note`. Student IDs must already exist in the roster. Dates should use `YYYY-MM-DD` format. `academic_records_template.csv` contains only the column headers.

## Risk screening

The rule-based score is visible and easy to explain. Low attendance, low grades, and missing assignments add points. These starter thresholds are not validated educational criteria. A flag should prompt a supportive human check-in, not be treated as a diagnosis or a definitive prediction.
