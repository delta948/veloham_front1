# VELOHAM Frontend

Frontend маркетплейса VELOHAM на React, TypeScript и Vite.

## Локальный запуск

```bash
cp .env.example .env
npm install
npm run dev
```

Локальное приложение будет доступно по адресу `http://127.0.0.1:5173`.

## Деплой на Vercel

1. Импортируйте этот репозиторий через **Add New > Project**.
2. Оставьте **Root Directory** корнем репозитория.
3. Framework Preset должен определиться как **Vite**.
4. Добавьте Production-переменные окружения:

```env
VITE_API_URL=https://ВАШ_BACKEND.onrender.com/api/v1
VITE_WS_URL=wss://ВАШ_BACKEND.onrender.com/ws
```

5. Нажмите **Deploy**.

Файл `vercel.json` уже настраивает production-сборку и корректное открытие внутренних страниц React Router без ошибки 404.

После получения адреса Vercel добавьте его в переменные backend на Render:

```env
CORS_ORIGIN=https://ВАШ_FRONTEND.vercel.app
PUBLIC_BASE_URL=https://ВАШ_FRONTEND.vercel.app
```

Затем перезапустите backend на Render.
