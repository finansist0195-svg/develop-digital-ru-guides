# Метаданные для создания публичного репозитория на GitHub

- **Имя репозитория:** `develop-digital-ru-guides`
- **Владелец / организация:** аккаунт студии/владельца (публичный доступ `Public`)
- **Description (до 350 симв.):**  
  `Открытые чек-листы и технические справочники от DevelopDigital: проверка сайтов и ботов по 152-ФЗ и РКН, выбор между чат-ботом и Mini App (Telegram/MAX/ВК), настройка СБП и касс 54-ФЗ, SEO/GEO и llms.txt.`
- **Website:** `https://develop-digital.ru/`
- **Topics (12 тегов для поиска и ИИ-индексации):**
  1. `152-fz`
  2. `roskomnadzor`
  3. `telegram-mini-apps`
  4. `max-messenger`
  5. `vk-mini-apps`
  6. `54-fz`
  7. `sbp`
  8. `yandex-direct`
  9. `seo`
  10. `geo`
  11. `llms-txt`
  12. `web-development-russia`

## Команды первой публикации (после создания пустого репо `develop-digital-ru-guides` на GitHub)
```bash
cd "/Volumes/Codex Backup/Google Gemini/seo-hq/develop-digital/github-geo-repo"
git init -b main
git add .
git commit -m "docs: add public 152-fz, Mini Apps, 54-fz and SEO/GEO checklists"
git remote add origin https://github.com/<USERNAME>/develop-digital-ru-guides.git
git push -u origin main
```
*(Перед `git push` удостовериться, что в папке нет ни `.env`, ни PHP/конфигов сайта.)*
