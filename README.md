<div align="center">

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Space+Grotesk&weight=700&size=38&pause=1200&color=FF4500&center=true&vCenter=true&width=820&lines=UI+CAPTURE+v37;PIXEL-PERFECT+SCREEN+STUDIO;ELEMENTS+%C2%B7+CROP+%C2%B7+RESPONSIVE+%C2%B7+BRAND" alt="UI Capture" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VERSION-37.0.0-FF4500?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Version 37.0.0" />
  <img src="https://img.shields.io/badge/MANIFEST-V3-111110?style=for-the-badge" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/LANG-EN%20%C2%B7%20RO%20%C2%B7%20RU-111110?style=for-the-badge" alt="Languages EN RO RU" />
  <img src="https://img.shields.io/badge/PRIVACY-100%25%20LOCAL-15803D?style=for-the-badge" alt="100% Local" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/0126a5c0-c5c2-4060-a6d9-92f082a8360f" alt="UI Capture Banner" width="100%" style="max-width: 820px; border-radius: 8px;" />
</p>


> **Инструмент для дизайнеров и разработчиков:** точный захват UI-элементов, обрезка с лупой 2×, полная склейка страниц (PNG / Split 4K / PDF), адаптивные скриншоты Mobile + Tablet в 2× Retina, Image Drop и инспектор цветов и шрифтов — полностью локально, без серверов и телеметрии.

</div>

---

## ⚡ Возможности

| Инструмент | Горячая клавиша | Что делает |
| :--- | :---: | :--- |
| **🎯 Element** | `Alt+1` | Умное выделение DOM-элементов, навигация `↑` / `↓` по родителю и потомкам, авто-склейка высоких блоков и 10 стилей рамок |
| **✂️ Custom Area** | *настраивается* | Свободное выделение с направляющими, **лупой 2×**, фиксацией пропорций (`Free`, `16:9`, `1:1`), вводом `W × H` в px и копированием (`Ctrl+C`) |
| **🖥️ Viewport** | `Alt+2` | Мгновенный снимок видимой области экрана с учётом DPR |
| **📜 Full Page** | `Alt+3` | Пре-скролл для *Lazy Load* и анимаций, автоматическое скрытие `fixed` / `sticky` шапок и 3 режима экспорта: **Single**, **Split 4K** (для Figma) и **Multi-page A4 PDF** |
| **📱 Mobile + Tablet** | *настраивается* | Нативная эмуляция через Chrome DevTools Protocol: полная страница в **2× Retina** для **Mobile (`390px`)**, **Tablet (`768px`)** или **обоих** в один клик |
| **🖼️ Image Drop** | *настраивается* | Перетаскивание картинок с сайтов, рабочего стола или вставка `Ctrl+V` — сохранение в `RAW` или `FRAMED` с мгновенным превью и `Copy PNG` |
| **🎨 Colors & Fonts** | *настраивается* | Инспектор дизайн-системы: палитра `#HEX` (копирование по клику), активные шрифты и начертания, типографическая шкала (`H1–H3`, `Body`) и экспорт `:root CSS` |
| **🎛️ Detach Window** | `Alt+M` | Открепление меню в отдельное плавающее окно поверх экрана |

---

## 🖼️ Frame Studio и настройки

Встроенная панель **Settings** разделена на 3 вкладки (`Frame`, `Style`, `Keys`) с закреплённым **Live Preview**:

- **Оформление скриншота (Framed Matte Shot):** выбор фона (Stone, Ink, White, Transparent или свой HEX), отступы (`S / M / L`), скругление углов (`0 / 8 / 16px`), тень (`Off / Soft / Hard`) и шапка окна (`Off / Dots / Domain`).
- **Экспорт:** выбор формата **PNG (lossless)** или **WEBP (92%)**, настройка подпапки внутри `Downloads/` и автоматическое именование файлов по домену (`domain-YYYY-MM-DD-HHMMSS.png`).
- **Кастомизация:** 4 акцентных цвета интерфейса (`#FF4500`, `#00D26A`, `#58A6FF`, `#F59E0B`), **10 анимированных рамок** захвата (`Base`, `Dashed`, `Thick Brutal`, `Pulse`, `Target`, `Crosshair`, `Inverted`, `CRT Scanline`, `Cyber Glitch`, `Terminal Hacker`) и **15 анимированных SVG-логотипов**.
- **Языки:** мгновенное переключение между **English**, **Română** и **Русский**.

---

## ⚙️ Архитектура

<details>
<summary><b>Показать структуру проекта</b></summary>

- **`manifest.json`** — конфигурация Manifest V3, горячие клавиши и разрешения.
- **`background.js`** — сервис-воркер: глобальные команды (`Alt+1/2/3/M`), захват вкладки, эмуляция Mobile/Tablet 2× через `chrome.debugger`, загрузка изображений и сохранение в выбранную подпапку.
- **`content.js`** — вся интерактивная логика на странице (Shadow DOM изоляция): умный выбор элемента, Custom Area с лупой 2×, склейка Full Page + встроенный генератор PDF без зависимостей, Image Drop и панель Colors & Fonts.
- **`popup.html` / `popup.js`** — бруталистская панель управления, выбор устройств Mobile/Tablet, настройки с Live Preview и локализация (`EN / RO / RU`).

</details>

---

## 🚀 Установка

1. Скачайте этот репозиторий на компьютер.
2. Распакуйте архив в удобную папку.
3. Откройте Google Chrome и перейдите по адресу `chrome://extensions/`.
4. Включите **Режим разработчика** (*Developer mode*) в правом верхнем углу.
5. Нажмите **Загрузить распакованное** (*Load unpacked*).
6. Выберите папку **`Ui inspector`**.

> Все горячие клавиши можно изменить в любой момент на странице `chrome://extensions/shortcuts`.

---

## 🕹️ Быстрый старт

1. Нажмите на иконку **UI Capture** или используйте горячие клавиши (`Alt+1`, `Alt+2`, `Alt+3`, `Alt+M`).
2. В режиме **Element** наведите курсор на нужный блок (используйте `↑` / `↓` для точного выбора родителя или дочернего элемента) и кликните.
3. В режиме **Custom Area** выделите область, при необходимости поправьте размеры вручную, нажмите `Enter` для сохранения или `Ctrl+C` для копирования в буфер.
4. Файл автоматически сохранится в `Downloads` (или в указанную вами подпапку) с именем вида `site-2026-11-26-143000.png`.

---

## 🔐 Разрешения и приватность

Расширение работает **полностью локально** в вашем браузере и не отправляет данные на сторонние серверы.

- `activeTab` / `tabs` — доступ к активной вкладке для расчёта координат и захвата экрана.
- `scripting` — подключение инструментов выделения на странице по запросу.
- `downloads` — сохранение готовых PNG, WEBP и PDF файлов.
- `storage` — локальное хранение ваших настроек (рамка, язык, стиль, папка).
- `clipboardWrite` — копирование скриншотов, HEX-кодов и CSS-переменных в буфер обмена.
- `debugger` — используется исключительно для эмуляции экранов **Mobile / Tablet (2× Retina)** во время снимка и сразу отключается.
- `<all_urls>` — работа инструментов на любых сайтах.

---

<div align="center">

### 💻 Разработчики

Этот проект разработан **Maxim** — ✈️ <a href="https://t.me/Scheptic" target="_blank">Telegram (@Scheptic)</a> при поддержке **Antigravity (AI)** — 🌌 <a href="https://antigravity.google/" target="_blank">antigravity.google</a> для генерации и оптимизации кода.

> *"Built with cold logic and pixel-perfect precision."*

<img src="https://komarev.com/ghpvc/?username=maxim-pintea-ui-capture&color=FF4500&style=for-the-badge&label=VISITS" alt="Profile Views" />

</div>
