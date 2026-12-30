# Simply Chocolate

Адаптивний лендінг для бренду шоколаду ручної роботи з доставкою по Україні, реалізований у підході Mobile First із модульною структурою HTML-паршалів і CSS-файлів.

**Live Demo:** [https://serg0372.github.io/Chocolate-store/](https://serg0372.github.io/Chocolate-store/)

## Дизайн
**Макет:** [Simply Chocolate](https://www.figma.com/design/FvSZtpzjXOlYsf04gHuXK8/x-%E2%9C%85-Done--Simply-Chocolate--Version-1.0---Copy-?node-id=609-1205&p=f&t=xuJ8rbAZPRo1spGf-0)

## PageSpeed Insights

| Метрика | Мобільний | Комп'ютер |
| :--- | :---: | :---: |
| Ефективність | 99 | 100 |
| Доступність | 96 | 96 |
| Оптимальні методи | 100 | 100 |
| SEO | 100 | 100 |
| Агентний вебперегляд | 2/2 | 2/2 |

## Стек

- **HTML5** — семантична розмітка, `<load>`-паршали (`vite-plugin-html-inject`), ARIA-атрибути
- **CSS3** — Mobile First (320px / 768px / 1200px), Flexbox, CSS Custom Properties (`:root`), `calc()`, `modern-normalize`
- **PostCSS & Vite** — `postcss-sort-media-queries`, `vite-plugin-full-reload`, збірка в `dist/`
- **Графіка та шрифти** — SVG-спрайт, `srcset` (1x, 2x) і `@media (min-resolution: 192dpi)`, локальний шрифт Montserrat (`.woff2`, `font-display: swap`)
- **Якість коду** — Stylelint (`stylelint-config-clean-order`), Prettier

## Особливості реалізації

- Секції: Hero, Benefits, Ingredients (інтерактивні оверлеї-описи), How it's made, Our products (каталог із `<data>`), Top sellers, Reviews, Footer.
- Доступність і UX: `:focus-visible`, `prefers-reduced-motion`, мобільне меню, модальне вікно відгуку, кнопка прокрутки вгору та форма підписки.

## Структура проєкту

```text
src/
├── css/
│   ├── base/
│   │   ├── base.css
│   │   ├── fonts.css
│   │   ├── reset.css
│   │   └── variables.css
│   ├── components/
│   │   ├── buttons.css
│   │   ├── forms.css
│   │   ├── icons.css
│   │   ├── img.css
│   │   ├── mobile-menu.css
│   │   ├── modal.css
│   │   └── overlay.css
│   ├── layout/
│   │   ├── footer.css
│   │   └── header.css
│   ├── sections/
│   │   ├── benefits-section.css
│   │   ├── hero.css
│   │   ├── ingredients-section.css
│   │   ├── made-section.css
│   │   ├── product-section.css
│   │   ├── reviews-section.css
│   │   └── sellers-section.css
│   └── styles.css
├── img/
├── js/
└── partials/
    ├── global/
    │   ├── button-scroll.html
    │   ├── footer.html
    │   ├── header.html
    │   ├── mobile-menu.html
    │   └── modal.html
    └── sections/
        ├── benefits-section.html
        ├── hero.html
        ├── ingredients-section.html
        ├── made-section.html
        ├── product-section.html
        ├── reviews-section.html
        └── sellers-section.html
