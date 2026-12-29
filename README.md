# ДИКИЙ ЛЕС — Операция WILD-2027

Мобильный веб-клиент игры на React + Supabase.

## Запуск локально
1. Установить Node.js 20+.
2. `npm install`
3. Скопировать `.env.example` в `.env` и заполнить URL + publishable key Supabase.
4. `npm run dev`

## Важно
Этот пакет — стартовая версия интерфейса и клиентского подключения. Не запускайте реальную игру, пока не применена серверная миграция, не проверены RLS-политики и не добавлены Edge Functions для безопасных действий ведущего/игроков. Никогда не размещайте `service_role` или secret key в браузере.

## Публикация
Импортируйте репозиторий в Vercel и добавьте переменные окружения:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Перед реальной игрой проведите тест на нескольких аккаунтах.

## SQL
The initial schema was created in Supabase SQL Editor during setup. The file
`supabase/migrations/0001_security_baseline.sql` is a security baseline for the
existing tables. Apply only after reviewing it. It intentionally denies direct
client table access until secure policies and server functions are implemented.
