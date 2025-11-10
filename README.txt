SHERIFF PWA — стартовый шаблон (KZ)

1) Разверните на HTTPS (Vercel/Netlify/Nginx). Файлы статичные.
2) В файле scripts/app.js замените:
   - AMOCRM_WEBHOOK_URL — ваш URL из amoCRM (триггер «Отправить webhook»).
   - KASPI_PAYMENT_LINK — ваша ссылка на удаленную оплату Kaspi Pay.
   - FCM_PUBLIC_VAPID_KEY — ключ при подключении FCM (опционально).
3) Иконки: /assets/icons/icon-192.png и icon-512.png — можно заменить на фирменные.
4) После деплоя зайдите с телефона (Chrome/Edge/Safari), нажмите «Добавить на экран».
5) Для пушей подключите FCM (docs: https://firebase.google.com/docs/cloud-messaging).
6) Для интеграции с amoCRM используйте вебхуки (docs: https://www.amocrm.ru/developers/content/crm_platform/webhooks-format).