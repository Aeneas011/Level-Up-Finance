# Грошик

Один файл `index.html`, без збірки. Ключ Supabase у ньому вже вписано.

1. Supabase, SQL Editor, New query: встав `schema.sql`, Run. Без цього збереження не працюватиме.
2. Supabase, Authentication, Sign In / Providers: Email увімкнений. Для себе вимкни Confirm email, або підтверди один лист.
3. Supabase, Authentication, URL Configuration: у Site URL встав адресу GitHub Pages.
4. GitHub: новий репозиторій, поклади `index.html`, Settings, Pages, Deploy from branch, `main` / root.
5. Відкрий сторінку, створи акаунт. Потім у Authentication вимкни Allow new users to sign up.

Publishable-ключ публічний за задумом, дані захищає RLS з `schema.sql`: кожен бачить тільки свій рядок. Секретний ключ (`sb_secret_...`) у файл вставляти не можна.

Усе зберігається одним JSON у таблиці `app_state`. Старі дані з попередніх версій підтягуються автоматично.
