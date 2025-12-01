# Email configuration

This file documents how to configure SMTP for the BabyCash backend.

- Development: edit `backend/src/main/resources/application.properties` (spring.mail.*).
- Production: set environment variables and use `application-prod.properties`.

Required env variables (example):
- DATABASE_URL (if using prod profile)
- DATABASE_USERNAME
- DATABASE_PASSWORD
- MAIL_FROM
- MAIL_ADMIN
- MAIL_PASSWORD (or set spring.mail.password)

For Gmail, use App Passwords and enable TLS (smtp.gmail.com:587).
