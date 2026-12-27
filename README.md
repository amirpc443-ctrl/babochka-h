# Babochka AI

Полноценный веб-сайт ИИ-ассистента с анимацией загрузки и звуком, стеклянной формой входа/регистрации, адаптивным чатом в стиле Gemini (ПК и смартфон), загрузкой и съёмкой фото с камеры, генерацией изображений, админ-панелью и постоянным хранением данных.

## Структура проекта

- `server.js` — Express-сервер (авторизация, база пользователей и чатов, глобальные настройки админа, прокси для Gemini API и генерации фото).
- `public/index.html` — весь интерфейс Babochka AI.
- `public/logo.jpg` — логотип Babochka AI.
- `render.yaml` — автоматическая конфигурация деплоя на Render с PostgreSQL.
- `.env.example` — пример переменных окружения.

## Как опубликовать на GitHub

1. Создайте новый репозиторий на GitHub (например, `babochka-ai`).
2. Загрузите все файлы из этой папки в репозиторий (или через Git):

```bash
git init
git add .
git commit -m "Initial commit: Babochka AI"
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/babochka-ai.git
git push -u origin main
```

## Как запустить на Render

### Вариант 1 — Автоматически (Blueprint с PostgreSQL)

1. Зайдите на [render.com](https://render.com) → **New +** → **Blueprint**.
2. Подключите ваш GitHub-репозиторий `babochka-ai`.
3. Render автоматически создаст веб-сервис `babochka-ai` и базу данных PostgreSQL `babochka-ai-db` — **все регистрации, чаты и настройки будут сохраняться постоянно для всех пользователей**.
4. После запуска откройте сайт, войдите как администратор, нажмите значок шестерёнки в левом нижнем углу и вставьте ваш Gemini API ключ (он сохранится на сервере и будет работать для всех пользователей).

### Вариант 2 — Вручную (Web Service)

1. **New +** → **Web Service** → выберите репозиторий.
2. Build Command: `npm install`
3. Start Command: `npm start`
4. Добавьте переменные окружения из `.env.example`:
   - `JWT_SECRET` — любая длинная случайная строка
   - `ADMIN_PHONE` — `+992077380900`
   - `ADMIN_PASSWORD` — `030610`
   - `DATABASE_URL` — строка подключения к PostgreSQL (рекомендуется для постоянного хранения)
   - `GEMINI_API_KEY` — необязательно (можно ввести прямо в админ-панели сайта)

## Локальный запуск

```bash
npm install
cp .env.example .env
npm start
```

Откройте `http://localhost:3000`.
