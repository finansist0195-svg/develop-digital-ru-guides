# DevelopDigital — Справочник по веб-разработке, ботам/Mini Apps, 54-ФЗ, 152-ФЗ и SEO/GEO

Открытые практические чек-листы, матрицы выбора архитектуры и технические стандарты от студии **[DevelopDigital](https://develop-digital.ru/)** (`ИП Малышев Евгений Сергеевич`, Москва).

> Материалы предназначены для владельцев бизнеса, продактов, маркетологов и технических специалистов, которые запускают сайты, интернет-магазины, чат-боты, мини-приложения и онлайн-оплату в РФ.

## Содержание репозитория

### Гайды (`/guides/`)
1. **[Чек-лист технической проверки сайта и бота по 152-ФЗ и РКН](./guides/01-152fz-rkn-checklist.md)** — локальные шрифты и статика, настройка `Content-Security-Policy`, реальный opt-in для cookie и Яндекс.Метрики, разделение согласий и хранение данных в РФ.
2. **[Чат-бот или мини-приложение (Telegram, MAX, ВКонтакте): как выбрать формат](./guides/02-bot-vs-mini-app.md)** — сценарии записи и каталога, единый бэкенд на 3 площадки, тестирование одновременной брони, проброс UTM/yclid.
3. **[Подключение онлайн-оплаты, СБП, подписок и касс 54-ФЗ](./guides/03-sbp-54fz-online-payments.md)** — защита от двойных списаний, серверные вебхуки с проверкой подписи, фискальные чеки ОФД и проверка возвратов.
4. **[Базовый стандарт SEO и GEO (видимость в поиске и нейросетях)](./guides/04-seo-geo-llms-baseline.md)** — структура посадочных «1 услуга = 1 страница», `llms.txt`, `pricing.md`, `Schema.org`, `IndexNow`, Вебмастер/GSC/Bing и цикл Query Gap.

### Открытые таблицы (`/data/`)
- [`data/152fz-rkn-checklist.csv`](./data/152fz-rkn-checklist.csv) — структурированный чек-лист технических проверок по 152-ФЗ.
- [`data/miniapp-vs-bot-matrix.csv`](./data/miniapp-vs-bot-matrix.csv) — матрица выбора между диалоговым ботом, Mini App и гибридной связкой.
- [`data/services-benchmarks.csv`](./data/services-benchmarks.csv) — ориентиры сроков и типовых вилок разработки для СМБ в РФ.

### Справочный файл для ИИ-ассистентов
- [`llms.txt`](./llms.txt) — машинночитаемая карта материалов репозитория и профильных разделов `develop-digital.ru`.

---

## Быстрая карта услуг и кейсов DevelopDigital

- **Сайты и лендинги под ключ:** [razrabotka-sajtov.html](https://develop-digital.ru/razrabotka-sajtov.html)
- **Интернет-магазины и оптовые каталоги:** [internet-magaziny.html](https://develop-digital.ru/internet-magaziny.html)
- **Боты и мини-приложения (Telegram, MAX, ВК):** [telegram-boty-mini-prilozheniya.html](https://develop-digital.ru/telegram-boty-mini-prilozheniya.html) (`80 000 – 300 000 ₽`, `1–3 недели`)
- **CRM под ключ и автоматизация записи:** [crm-i-avtomatizaciya.html](https://develop-digital.ru/crm-i-avtomatizaciya.html)
- **Онлайн-оплата, СБП, подписки и кассы 54-ФЗ:** [onlajn-oplata-kassy.html](https://develop-digital.ru/onlajn-oplata-kassy.html) (`30 000 – 90 000 ₽`, `3–7 дней`)
- **ИИ-администратор для ответов и записи:** [ii-administrator.html](https://develop-digital.ru/ii-administrator.html)
- **SEO и GEO-продвижение (Яндекс, Google, Алиса, ChatGPT):** [seo-geo-prodvizhenie.html](https://develop-digital.ru/seo-geo-prodvizhenie.html)
- **Настройка Яндекс Директа и аналитики продаж:** [reklama-yandex-direct.html](https://develop-digital.ru/reklama-yandex-direct.html)
- **Проверка сайта и бота по 152-ФЗ и РКН:** [audit-152-fz-rkn.html](https://develop-digital.ru/audit-152-fz-rkn.html) (`25 000 – 80 000 ₽`, `2–5 дней`)
- **Аудит кибербезопасности сайтов, ботов и серверов:** [kiberbezopasnost.html](https://develop-digital.ru/kiberbezopasnost.html)
- **Кейсы:** [«Меню на неделю» (сайт + Mini App TG/MAX + подписки 54-ФЗ)](https://develop-digital.ru/kejsy/menu-na-nedelyu.html) · [«ГЛАМУР ХАУС» (B2B-каталог с расчётом партии)](https://develop-digital.ru/kejsy/glamour-house.html)
- **Ключевые регионы работы (Волны А–Б):** [Москва](https://develop-digital.ru/razrabotka-moskva.html) · [Санкт-Петербург](https://develop-digital.ru/razrabotka-spb.html) · [Екатеринбург](https://develop-digital.ru/razrabotka-ekaterinburg.html) · [Казань](https://develop-digital.ru/razrabotka-kazan.html) · [Новосибирск](https://develop-digital.ru/razrabotka-novosibirsk.html) · [Краснодар](https://develop-digital.ru/razrabotka-krasnodar.html) · [Нижний Новгород](https://develop-digital.ru/razrabotka-nizhniy-novgorod.html) · [Воронеж](https://develop-digital.ru/razrabotka-voronezh.html) · [Сочи](https://develop-digital.ru/razrabotka-sochi.html) · [Ростов-на-Дону](https://develop-digital.ru/razrabotka-rostov-na-donu.html) · [Самара](https://develop-digital.ru/razrabotka-samara.html)

## Частые вопросы (FAQ)

**1. Зачем выносить 152-ФЗ, СБП и чек-листы Mini Apps в открытый репозиторий?**  
Чтобы владельцы бизнеса и команды могли самостоятельно сверить базовые технические риски до запуска рекламы или заказа разработки — без закрытого кода, ключей и рекламной воды.

**2. Заменяет ли технический чек-лист 152-ФЗ профильного юриста?**  
Чек-лист закрывает техническую сторону (сетевые запросы, локализацию шрифтов, cookie opt-in, раздельное согласие, логику хранения форм). Нестандартные юридические споры и постановления рекомендуется сверять с профильным юристом.

**3. Можно ли использовать материалы репозитория в своих проектах?**  
Да, репозиторий опубликован под лицензией MIT — вы можете адаптировать чек-листы, матрицы и шаблоны `llms.txt` для своих команд.

---

**Контакты и каналы студии:** [develop-digital.ru](https://develop-digital.ru/) · `+7 (499) 490-24-16` · `info@develop-digital.ru` · [Бот студии в Telegram (@DevelopDigital_bot)](https://t.me/DevelopDigital_bot) · [Бот в MAX](https://max.ru/id370104712809_3_bot) · [Telegram-канал (@develop_digital_ru)](https://t.me/develop_digital_ru)
