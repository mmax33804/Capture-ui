<div align="center">

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Space+Grotesk&weight=700&size=38&pause=1200&color=FF4500&center=true&vCenter=true&width=820&lines=UI+CAPTURE+v37;PIXEL-PERFECT+SCREEN+STUDIO;ELEMENTS+%C2%B7+CROP+%C2%B7+RETINA+2X+%C2%B7+BRAND" alt="UI Capture" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VERSION-37.0.0-FF4500?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Version 37.0.0" />
  <img src="https://img.shields.io/badge/MANIFEST-V3-111110?style=for-the-badge" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/LANG-EN%20%C2%B7%20RO%20%C2%B7%20RU-111110?style=for-the-badge" alt="Languages EN RO RU" />
  <img src="https://img.shields.io/badge/ZERO%20CLOUD-100%25%20LOCAL-15803D?style=for-the-badge" alt="100% Local" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/0126a5c0-c5c2-4060-a6d9-92f082a8360f" alt="UI Capture Banner" width="100%" style="max-width: 820px; border-radius: 8px;" />
</p>

<h3>Скриншоты, обрезка с лупой, адаптив 2× Retina и разбор дизайн-системы — в одном расширении.</h3>

<p>
  Никаких серверов, подписок и водяных знаков. Открыли сайт — забрали чистый блок, всю страницу целиком, мобильную версию или палитру с шрифтами за пару кликов.
</p>

</div>

---

## ⚡ 8 инструментов под рукой

| Инструмент | Клавиша | Зачем нужен |
| :--- | :---: | :--- |
| **Element** | `Alt+1` | Точный захват любого DOM-блока. Стрелки `↑` / `↓` переключают родителя и потомков, высокие секции склеиваются автоматически |
| **Custom Area** | *своя* | Выделение с направляющими и **лупой 2×**, ввод `W × H` в пикселях, пропорции `Free · 16:9 · 1:1`, `Enter` — сохранить, `Ctrl+C` — в буфер |
| **Viewport** | `Alt+2` | Моментальный снимок видимой области с учётом реального DPR экрана |
| **Full Page** | `Alt+3` | Пре-скролл под *Lazy Load* и анимации, скрытие липких шапок и 3 формата: **Single PNG/WEBP**, **Split 4K** (идеально для Figma) и **A4 PDF** |
| **Mobile + Tablet** | *своя* | Настоящая эмуляция через Chrome DevTools Protocol: полная страница в **2× Retina** для **Mobile (`390px`)**, **Tablet (`768px`)** или **обоих сразу** |
| **Image Drop** | *своя* | Перетащите картинку с сайта, рабочего стола или вставьте через `Ctrl+V` — мгновенное сохранение в `RAW` или в рамке + `Copy PNG` |
| **Colors & Fonts** | *своя* | Живой разбор страницы: палитра `#HEX` в стиле Pantone, список активных шрифтов и начертаний, шкала `H1–Body` и экспорт `:root CSS` |
| **Detach Window** | `Alt+M` | Открепляет меню в отдельное окно поверх браузера, чтобы не открывать попап каждый раз заново |

---

## 🎛️ Frame Studio и кастомизация

Вкладка **Settings** построена вокруг закреплённого **Live Preview** — вы сразу видите, как будет выглядеть готовый шот ещё до нажатия кнопки:

* **Оформление (`Frame`):** фон (*Stone*, *Ink*, *White*, *Transparent* или свой HEX), отступы `S / M / L`, скругление `0 / 8 / 16px`, тень `Off / Soft / Hard` и шапка окна `Off / Dots / Domain`.
* **Экспорт (`Export`):** `PNG (lossless)` или `WEBP (92%)`, выбор своей подпапки внутри `Downloads/` и аккуратные имена файлов по домену: `site-2026-11-26-143000.png`.
* **Стиль (`Style`):** 4 акцентных цвета (`#FF4500`, `#00D26A`, `#58A6FF`, `#F59E0B`), **10 анимированных рамок выделения** (от минимализма до *CRT Scanline*, *Glitch* и *Terminal Hacker*) и **15 анимированных SVG-логотипов**.
* **Языки:** мгновенное переключение **EN · RO · RU** прямо в шапке.

---

## 🚀 Установка за 30 секунд

1. Скачайте репозиторий и распакуйте архив.
2. Откройте в Chrome страницу `chrome://extensions/`.
3. Включите **Режим разработчика** (*Developer mode*) в правом верхнем углу.
4. Нажмите **Загрузить распакованное** (*Load unpacked*) и выберите папку **`Ui inspector`**.

> Горячие клавиши для любого инструмента можно настроить на странице `chrome://extensions/shortcuts`.

---

## ⚙️ Под капотом

<details>
<summary><b>Структура проекта и технологии</b></summary>

- **`manifest.json`** — Manifest V3, горячие клавиши и минимально необходимые разрешения.
- **`background.js`** — сервис-воркер: обработка команд, захват вкладок, эмуляция `390px` / `768px` (2×) через `chrome.debugger` и сохранение файлов.
- **`content.js`** — изолированный Shadow DOM UI: умный инспектор элементов, Custom Area с 2× лупой, склейка Full Page, встроенный генератор PDF без сторонних библиотек, Image Drop и панель Colors & Fonts.
- **`popup.html` / `popup.js`** — интерфейс расширения, выбор устройств Mobile/Tablet, настройки с Live Preview и локализация.

</details>

<details>
<summary><b>Разрешения и приватность (100% локально)</b></summary>

Расширение не использует внешние API, не собирает аналитику и не отправляет ваши скриншоты в сеть.

- `activeTab` / `tabs` — чтение размеров элементов и захват активной вкладки.
- `scripting` — запуск инструментов выделения на странице по вашему клику.
- `downloads` — сохранение PNG, WEBP и PDF на диск.
- `storage` — локальное хранение настроек рамки, языка и папки.
- `clipboardWrite` — копирование скриншотов, HEX-кодов и CSS-переменных.
- `debugger` — включается только на время съёмки Mobile/Tablet 2× и сразу отключается.
- `<all_urls>` — работа расширения на любых сайтах.

</details>

---

<div align="center">

### 💻 Авторы

Разработано **Maxim** — ✈️ <a href="https://t.me/Scheptic" target="_blank">Telegram (@Scheptic)</a> при поддержке **Antigravity (AI)** — 🌌 <a href="https://antigravity.google/" target="_blank">antigravity.google</a>.

> *"Built with cold logic and pixel-perfect precision."*

<img src="https://komarev.com/ghpvc/?username=maxim-pintea-ui-capture&color=FF4500&style=for-the-badge&label=VISITS" alt="Profile Views" />

</div>
