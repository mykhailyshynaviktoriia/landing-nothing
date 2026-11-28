# Лендінг Nothing

- Варіант: 2
- Макет (Figma): https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6802-139&p=f&t=tAUceb5DWq1YiU9g-0
- Демо (GitHub Pages): https://mykhailyshynaviktoriia.github.io/landing-nothing/

## Команди запуску

    npm install
    npm run dev
    npm run build
    npm run preview
    npm run lint
    npm run format
    npm run images

## Декомпозиція сторінки на BEM-блоки

- header (c-header) — верхня панель навігації, логотип бренду та елементи керування.
- hero — головний екран із заголовком (Bring joy back to the everyday) та банером (hero-banner.webp).
- recommended — блок рекомендованих товарів (наприклад, Phone (1) та аксесуари).
- categories — розділ перегляду товарів за категоріями.
- footer (c-footer) — підвал сторінки з додатковою інформацією та посиланнями.

## Архітектура стилів

Стилі організовано на базі SCSS із поєднанням методології BEM (іменування блоків, елементів і модифікаторів) та шаруватої архітектури ITCSS (від базових налаштувань, змінних, міксинів і скидання стилів до сітки, компонентів та утиліт), зібраних через Vite та Pug.

## Сітка: параметри та реалізація

- Ключові точки адаптивності (breakpoints): 320px, 744px, 1260px.
- Реалізація: сітка побудована на CSS Grid / Flexbox із контейнером та адаптивними колонками і відступами (gap / padding), які змінюються між мобільною, планшетною та десктопною ширинами.

## Перевірка Pixel Perfect, W3C Validator та PageSpeed Insights

- W3C Markup Validation: HTML/розмітка перевірена у W3C Validator без помилок.
- Google PageSpeed Insights: показники продуктивності — 95+ на мобільних пристроях та 100 на десктопі після розміщення hero-banner.webp у public/ і оптимізації завантаження.
- Pixel Perfect: звірка накладання макета на живу верстку виконана на ширинах 320px, 744px та 1260px.

| Перевірка | Скріншот |
| --- | --- |
| W3C Validator | ![W3C Validator](./screenshots/w3c-validation.png) |
| PageSpeed Mobile (95+) | ![PageSpeed Mobile](./screenshots/pagespeed-mobile.png) |
| PageSpeed Desktop (100) | ![PageSpeed Desktop](./screenshots/pagespeed-desktop.png) |
| Pixel Perfect 320px | ![Pixel Perfect 320px](./screenshots/pixel-perfect-320.png) |
| Pixel Perfect 744px | ![Pixel Perfect 744px](./screenshots/pixel-perfect-744.png) |
| Pixel Perfect 1260px | ![Pixel Perfect 1260px](./screenshots/pixel-perfect-1260.png) |
