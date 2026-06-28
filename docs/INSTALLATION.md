# Installation Guide

This guide explains basic setup options for Target Mathematics.

---

## Option 1: Static HTML Setup

Use this option if you are working only with HTML, CSS, JavaScript, SVG, and static lessons.

### Requirements

- Web browser
- Git
- Optional: local server

### Steps

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/target-mathematics.git
```

Open the folder:

```bash
cd target-mathematics
```

Run a local server:

```bash
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000
```

---

## Option 2: PHP/MySQL Setup

Use this option if the platform includes login, homework submission, dashboards, reports, or database features.

### Requirements

- PHP
- MySQL
- Apache or Nginx
- Local server such as XAMPP, MAMP, or a hosting provider

### Steps

1. Upload project files to your server.
2. Create a MySQL database.
3. Configure database credentials.
4. Import database schema if provided.
5. Open the site in your browser.
6. Test login, homework, dashboard, and report features.

---

## Deployment Notes

For shared hosting such as Hostinger:

- Upload files through File Manager or Git deployment.
- Keep configuration files private.
- Do not upload `.env` files publicly.
- Test file permissions for uploads.
- Check PHP version compatibility.

---

## Troubleshooting

### Math does not render

Check that KaTeX or the selected math rendering library is loaded correctly.

### SVG diagrams are not visible

Check file paths and browser console errors.

### Homework upload fails

Check upload folder permissions and file size limits.

### Database connection fails

Check database name, username, password, host, and PHP configuration.
