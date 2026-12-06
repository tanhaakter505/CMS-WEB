# Complaint Management System (CMS) — XAMPP Web Version

A PHP + MySQL web adaptation of the original modular C Complaint Management System. The web interface uses HTML, CSS and JavaScript, with role-based workspaces for Admin, Department Manager, Support Staff and User.

## Design

The authenticated dashboards use a modern purple-and-white layout inspired by the supplied reference: dark purple role sidebar, top account bar, responsive content area, summary cards, complaint tables, quick actions, notices and reporting panels. Each stakeholder sees role-specific navigation and data.

## Requirements

- XAMPP (Apache + MySQL)
- PHP 8.1+ recommended, with PDO MySQL and mbstring enabled
- Modern browser

## Install on Windows / XAMPP

1. Extract this folder into `C:\xampp\htdocs\CMS_Web`.
2. Start **Apache** and **MySQL** in XAMPP Control Panel.
3. Open `http://localhost/phpmyadmin`.
4. Select **Import**, choose `database/cms.sql`, and import it.
5. Open `http://localhost/CMS_Web/`.

Database defaults are configured in `config.php` for a standard XAMPP installation (`root` with an empty password). Change them if your local MySQL credentials differ.

## Demo administrator

- Email: `admin@gmail.com`
- Password: `ChangeMe123!`
- Security answer for password recovery: `purple`

Change the demo password after the first login. The demo security answer is also public; change it or replace the demo account before sharing this installation with others. Do not use demo credentials on a public production server.

## Registration and roles

New accounts are submitted for administrator approval. Users can register as User, Support Staff or Department Manager. Admin accounts are provisioned through the SQL seed or database administration; public self-registration cannot create an Admin account.

## Main capabilities

- User registration, approval workflow, login lockout, password recovery and password change
- Complaint submission, tracking, editing/cancellation while pending, reopen, rating and feedback
- Manager assignment, priority updates, auto-assignment, escalation review and staff notices
- Staff work start, replies, resolution and escalation
- Admin account approval/blocking, unlock, broadcast notice and system reports
- Notifications, reports and MySQL-backed persistence

## Original C project

The original `.c` and `.h` source files are preserved in `original_c_source/` for reference. The web application is a PHP/MySQL adaptation of the C system's role-based complaint workflow; it is not a browser-based C executable.

## Verification and known limitations

- PHP syntax was checked with PHP CLI. A full login/registration/complaint workflow still needs to be tested on your own XAMPP installation with Apache, MySQL, PDO MySQL and mbstring enabled.
- The current database schema does not contain a department table or a manager-to-department relationship. Therefore, Department Manager accounts currently see and manage system-wide complaints rather than only one department. Add department records and ownership rules before treating this as a department-isolated production system.
- This is a student-project web adaptation, not a security-audited production service.

## Notes

- Keep `config.php`, database credentials and real user data private.
- Use HTTPS, a production-grade deployment configuration, backups and security review before public production use.
- The included SQL seed creates a demo administrator account. Reset its password immediately after setup.
