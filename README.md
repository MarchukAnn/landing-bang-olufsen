# Bang & Olufsen — адаптивний лендінг (Lab 10)

Фінальний проєкт: адаптивний лендінг за макетом Figma, **без JavaScript**.
Збірка: Vite + Vituum + Pug + SCSS (на основі lab-09).

- **Варіант 1:** Bang & Olufsen — методології **BEM + SMACSS**
- **Макет:** [Figma — BOSE New Version](https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6817-211)
- **Demo:** https://marchukann.github.io/landing-bang-olufsen/

## Команди

| Команда           | Що робить                                                                    |
| ----------------- | ---------------------------------------------------------------------------- |
| `npm install`     | встановлює залежності                                                        |
| `npm run dev`     | dev-сервер Vite                                                              |
| `npm run build`   | production-збірка в `dist/`                                                  |
| `npm run preview` | локальний перегляд збірки (`http://localhost:4173/landing-bang-olufsen/`)    |
| `npm run lint`    | Stylelint (`src/**/*.scss`) + `prettier --check`                             |
| `npm run format`  | форматує проєкт Prettier                                                     |
| `npm run images`  | з `src/assets/images-src/*.jpg` генерує AVIF / WebP / JPEG у кількох ширинах |

Pre-commit (husky + lint-staged) запускає Stylelint і Prettier, `commit-msg` (commitlint) вимагає
повідомлення у форматі Conventional Commits.

## Декомпозиція сторінки на BEM-блоки

```
page
├── skip-link                         посилання «Skip to content»
├── header                            шапка поверх hero
│   ├── header__logo / __logo-img
│   ├── header__actions
│   ├── header__phone / __phone-text  номер зʼявляється на hover
│   └── header__burger / __icon (--default, --hover)
├── menu                              оверлей меню (:target)
│   ├── menu__header / __logo / __close
│   ├── menu__body / __nav / __link
│   └── menu__contacts / __phone / __call
├── hero                              повноширинне фото + H1
│   └── hero__picture / __img / __shade / __content / __title
├── recommended                       секція Recommended
│   ├── title (+ recommended__title)  блок заголовка секції
│   └── recommended__list / __item
│       └── product-card              картка товару
│           └── product-card__media / __picture / __img / __title / __text / __price
├── categories                        секція Categories
│   ├── categories__title / __list / __item
│   ├── category                      категорія (2 фото + підпис)
│   │   └── category__media / __picture / __img / __title
│   └── button (+ categories__more)   кнопка View all
├── banner                            повноширинний банер
│   └── banner__picture / __img
├── about                             секція «Timeless, for 50 years and counting»
│   └── about__inner / __title / __text
└── contact                           секція Contact us
    ├── contact__title / __form / __submit / __info
    ├── field                         поле форми
    │   └── field__label / __control (--textarea)
    ├── button (+ contact__submit)    кнопка Send
    └── contacts                      контакти (dl)
        └── contacts__label / __value / __link
```

Окремі блоки, що використовуються в кількох секціях: `title`, `button`, `field`, `product-card`, `category`.
Зовнішні відступи й позиції в сітці задає **батьківський блок через мікс**
(наприклад, `<a class="button categories__more">`, `<h2 class="title recommended__title">`).

## Архітектура стилів (SMACSS)

```
src/styles/
├── main.scss        # єдина точка входу, порядок = порядок каскаду
├── abstracts/       # змінні (токени), брейкпоінти + mq(), rem(), міксини — без виводу CSS
├── theme/           # токени як CSS custom properties (кольори, шрифт, сітка, розміри за екранами)
├── base/            # reset, типографіка, a11y — лише теги й атрибути, жодних класів
├── layout/          # l-grid, l-section — великі області сторінки (префікс l-)
├── modules/         # BEM-блоки: один блок = один файл (_header.scss, _button.scss ...)
└── state/           # стани (префікси is- / has-, :target, :user-invalid)
```

**Порядок каскаду:** `theme → base → layout → modules → state`. Кожен наступний шар має
більшу «вагу» через порядок у файлі, тому `!important` та id не потрібні; специфічність
у модулях однакова (один клас), стани перебивають модулі тільки завдяки порядку.

**Правила іменування:**

- БЕМ: `block`, `block__element`, `block--modifier` (без «елемента елемента»);
- `l-` — layout (`.l-grid`, `.l-section`), `is-` / `has-` — стани (`.is-visually-hidden`);
- один блок — один partial; у блоках немає id і тегових селекторів, вкладеність ≤ 3, `!important` не використовується;
- breakpoints — тільки через `@include mq('tablet' | 'desktop')` (mobile first, `min-width`);
- розміри — через `rem()`, значення — через токени (`var(--color-*)`, `var(--fs-h1)` ...).

Stylelint (`.stylelintrc.json`) перевіряє `selector-class-pattern` (БЕМ + префікси `l-`, `is-`, `has-`),
`selector-max-id: 0`, `max-nesting-depth: 3`, `declaration-no-important` і заборону тегових
селекторів у `modules/`, `layout/`, `state/`.

### Дизайн-токени

| Токен             | Значення                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------- |
| Шрифт             | Manrope 400 / 500 / 600 / 700 (`font-display: swap`)                                      |
| `--color-ink`     | `#1b2129` — текст, заголовки, hover кнопки                                                |
| `--color-accent`  | `#f98820` — кнопки                                                                        |
| `--color-pressed` | `#010810` — кнопка `:active`                                                              |
| `--color-soft`    | `#f9f9f9` — картки, поля, меню                                                            |
| `--color-cream`   | `#fcfaee` — секція About                                                                  |
| `--color-border`  | `#dbdbdb` — рамка поля на hover                                                           |
| `--color-muted`   | `#727277` — placeholder, підписи (макет `#7e7e83`, трохи темніший заради контрасту 4.5:1) |
| H1 hero           | 36/36 · 48/48 · 56/56 px (mobile · tablet · desktop)                                      |
| H2                | 32/32 · 40/40 · 48/48 px                                                                  |
| Відступ секцій    | 64 · 120 · 120 px (між Recommended і Categories 96 · 120 · 120)                           |
| Радіус            | 8px                                                                                       |
| Transition        | `0.3s ease`                                                                               |

Токени описані в `abstracts/_variables.scss`, у CSS потрапляють через `theme/_custom-properties.scss`.

## Модульна сітка

| Екран               | Колонки | Колонка | Gutter | Margin                 |
| ------------------- | ------- | ------- | ------ | ---------------------- |
| 320 (mobile)        | 2       | 130px   | 20px   | 20px                   |
| 744 (tablet)        | 6       | 80px    | 24px   | 72px                   |
| 1260 (desktop, max) | 12      | 63px    | 24px   | 120px (контент 1020px) |

Сітка — блок `.l-grid` (`layout/_grid.scss`) на CSS Grid:
`grid-template-columns: repeat(var(--grid-columns), minmax(0, 1fr))`, `column-gap: var(--grid-gutter)`,
`padding-inline: var(--grid-margin)`, `max-width: 1260px` + `margin-inline: auto`.
Параметри сітки змінюються через custom properties в `theme/_custom-properties.scss`.
Списки (`recommended__list`, `categories__list`) використовують `subgrid`, тож елементи
стоять по колонках сітки: картка Recommended — `span 4` з 12 на desktop і на весь рядок на mobile/tablet;
у Categories два фото — 1+1 / 3+3 / 6+6 колонок; текст About — колонки 4–6 (tablet) і 8–12 (desktop);
форма Contact — колонки 1–6, контакти — 8–12.
Hero і банер виходять за межі сітки на всю ширину viewport.
Режим налагодження: `.l-grid--debug` (розкоментувати рядок у `src/layouts/main.pug`).

## Зображення та шрифти

- Джерела — `src/assets/images-src/`, `npm run images` робить AVIF / WebP / JPEG у кількох ширинах;
  `<picture>` + `srcset` + `sizes` + `width` / `height`; `loading="lazy"` нижче першого екрана, hero — `fetchpriority="high"`.
- Кадрування hero та банера (Image logic): `object-fit: cover` + `object-position: 50% 50%`
  (desktop — заповнює ширину, mobile/tablet — висоту, центр кадру).
- Іконки — інлайн-SVG (`currentColor`), логотип — оптимізований PNG (у Figma він растровий).
- Шрифт Manrope — Google Fonts з `preconnect` і `display=swap`.

## Меню без JavaScript, стани, доступність

- Меню — оверлей `#menu`, що відкривається через `:target` (`href="#menu"`), закривається посиланням `#top`
  або переходом на секцію (target змінюється). Обмеження підходу: після відкриття фокус залишається
  на кнопці-бургері (Tab далі веде в меню), Esc не закриває, у history зʼявляється запис.
- Стани: hover телефону (зʼявляється номер) і бургера (змінюється іконка), кнопка default / hover / `:active`,
  поля default / hover / `:focus-visible` / заповнене (`:not(:placeholder-shown)`) / `:user-invalid`,
  `:focus-visible` для всіх інтерактивних елементів.
- Іконки-кнопки мають `aria-label`, є skip-link, у форми — `label`, `type`, `name`, `autocomplete`, `required`.
- `tel:` і `mailto:` у меню та блоці контактів.

## Pixel perfect

| 320                                  | 744                                  | 1260                                   |
| ------------------------------------ | ------------------------------------ | -------------------------------------- |
| ![PerfectPixel 320](docs/pp-320.png) | ![PerfectPixel 744](docs/pp-744.png) | ![PerfectPixel 1260](docs/pp-1260.png) |

## W3C Validator

![W3C](docs/w3c.png)

## PageSpeed Insights

| Mobile                                         | Desktop                                          |
| ---------------------------------------------- | ------------------------------------------------ |
| ![PageSpeed mobile](docs/pagespeed-mobile.png) | ![PageSpeed desktop](docs/pagespeed-desktop.png) |

## Розмір збірки

Результат `npm run images` та `npm run build`:

| Файл                                   | Розмір    | Gzip    |
| -------------------------------------- | --------- | ------- |
| `dist/index.html`                      | 20.53 kB  | 4.79 kB |
| `dist/assets/main-*.css`               | 11.07 kB  | 2.82 kB |
| логотип (PNG, оптимізований)           | 14.49 kB  | —       |
| найбільше зображення (`hero-2400.jpg`) | 327.95 kB | —       |

Усі згенеровані зображення (11 джерел → 90 файлів у кількох ширинах):

| Формат                    | Сумарний розмір |
| ------------------------- | --------------- |
| AVIF                      | 430.2 KB        |
| WebP                      | 728.3 KB        |
| JPEG                      | 1103.8 KB       |
| оригінали (`images-src/`) | 1253.8 KB       |

Браузер завантажує лише один файл із `srcset` для свого екрана й формату (AVIF/WebP/JPEG), тому реальне
завантаження значно менше за суму.
