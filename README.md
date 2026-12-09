<div align="center">

<img src="assets/banner.png" alt="MultiClipboard — история буфера обмена" width="100%">

<br>

[![Скачать установщик](https://img.shields.io/badge/Скачать-установщик-14b8a6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mr-muriel/MultiClipboard/releases/latest/download/MultiClipboard-Setup.exe)
&nbsp;
[![Скачать portable](https://img.shields.io/badge/Скачать-portable-1f2937?style=for-the-badge&logo=files&logoColor=white)](https://github.com/mr-muriel/MultiClipboard/releases/latest/download/MultiClipboard-Portable.zip)

[![Версия](https://img.shields.io/github/v/release/mr-muriel/MultiClipboard?color=14b8a6&label=версия)](https://github.com/mr-muriel/MultiClipboard/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?logo=windows)
![.NET](https://img.shields.io/badge/.NET%20Framework-4.8-512bd4)
[![Загрузки](https://img.shields.io/github/downloads/mr-muriel/MultiClipboard/total?color=14b8a6&label=загрузки)](https://github.com/mr-muriel/MultiClipboard/releases)

**Всё, что вы копировали, — в одном окне у курсора.**
Текст, ссылки, картинки и файлы. Поиск, закрепление и вставка в одно нажатие.

</div>

---

## Возможности

<table>
<tr>
<td width="50%" valign="top">

### 📋 История под рукой
Окно открывается по <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> прямо у курсора и вставляет выбранную запись в то окно, где вы работали.

### 🔎 Поиск и фильтры
Мгновенный поиск по всей истории и фильтры: закреплённые, текст, картинки, файлы.

### 📌 Закрепление
Важное не потеряется: закреплённые записи не удаляются при очистке и обрезке истории.

</td>
<td width="50%" valign="top">

### ⚡ Быстрые клавиши
<kbd>Enter</kbd> — вставить, <kbd>Shift</kbd> + <kbd>Enter</kbd> — только скопировать, <kbd>Ctrl</kbd> + <kbd>P</kbd> — закрепить, <kbd>Del</kbd> — удалить, <kbd>Ctrl</kbd> + <kbd>1…9</kbd> — выбрать по номеру.

### 🔒 Приватность
Список программ-исключений (например, менеджеры паролей). Всё хранится только на вашем компьютере.

### 🎨 Своё оформление
13 тем, 8 стилей окна, десятки шрифтов, акцентный цвет, своё название и значок программы. Всё меняется сразу, без перезапуска.

</td>
</tr>
</table>

## Скриншоты

<div align="center">
<img src="assets/screenshots/history.png" width="40%" alt="Окно истории">
&nbsp;
<img src="assets/screenshots/history-light.png" width="40%" alt="Окно истории, светлая тема">
</div>

<br>

<img src="assets/screenshots/main.png" width="100%" alt="Главное окно">

<details>
<summary><b>Ещё оформления</b> — светлая тема, верхнее меню, «терминал»</summary>
<br>

<img src="assets/screenshots/light.png" width="100%" alt="Светлая тема">
<img src="assets/screenshots/design.png" width="100%" alt="Раздел «Оформление»">
<img src="assets/screenshots/terminal.png" width="100%" alt="Стиль «Терминал»">

</details>

## Установка

| | Установщик | Portable |
|---|---|---|
| **Файл** | [`MultiClipboard-Setup.exe`](https://github.com/mr-muriel/MultiClipboard/releases/latest/download/MultiClipboard-Setup.exe) | [`MultiClipboard-Portable.zip`](https://github.com/mr-muriel/MultiClipboard/releases/latest/download/MultiClipboard-Portable.zip) |
| **Права администратора** | не нужны | не нужны |
| **Где хранятся данные** | `%AppData%\MultiClipboard` | папка `Data` рядом с программой |
| **Ярлыки и автозапуск** | ✅ создаёт сам | включается в настройках |
| **Удаление** | «Приложения» в Windows или ярлык удаления | удалить папку |

**Установщик.** Запустите `MultiClipboard-Setup.exe`, выберите папку и ярлыки, нажмите «Установить». Новая версия ставится поверх старой, настройки и история сохраняются.

**Portable.** Распакуйте архив в любую папку, например на флешку, и запустите `MultiClipboard.exe`. Файл `portable.txt` рядом с программой включает портативный режим. Если его удалить, данные будут храниться в профиле Windows.

> [!NOTE]
> Windows SmartScreen может предупредить о неизвестном издателе, потому что программа не подписана сертификатом. Нажмите «Подробнее» → «Выполнить в любом случае».

## Как пользоваться

1. Копируйте как обычно: <kbd>Ctrl</kbd> + <kbd>C</kbd>, скриншоты, файлы в проводнике.
2. Нажмите <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd>, и рядом с курсором откроется история.
3. Начните печатать для поиска или выберите запись стрелками и нажмите <kbd>Enter</kbd>.

Программа работает в фоне. Значок в трее открывает настройки, правый клик по нему — быстрое меню: пауза записи, очистка буфера, выход.

## Вопросы

<details>
<summary><b>Сколько записей хранится?</b></summary>

По умолчанию 300. Можно поставить от 50 до 2000 в разделе «История буфера» → «Хранение». Закреплённые записи при обрезке не удаляются.
</details>

<details>
<summary><b>Сочетание клавиш уже занято</b></summary>

Откройте «История буфера» → «Открыть историю», нажмите на поле и задайте новое сочетание. Если сочетание занято другой программой, MultiClipboard предупредит об этом.
</details>

<details>
<summary><b>Окно истории мешает в играх</b></summary>

Включите «Не открывать в полноэкранных играх и презентациях». Обычно этот параметр включён сразу.
</details>

<details>
<summary><b>Куда что-то отправляется?</b></summary>

Никуда. История, картинки и настройки хранятся только на вашем компьютере.
</details>

## Требования

- Windows 10 или 11 (x64 / x86)
- .NET Framework 4.8 — уже встроен в Windows 10 (версия 1903 и новее) и Windows 11

---

<div align="center">
<sub>Другие программы автора: <a href="https://github.com/mr-muriel/AISpellChecker">AI SpellChecker</a> — проверка текста нейросетью · <a href="https://github.com/mr-muriel/AutoCopy">AutoCopy</a> — копирование без Ctrl+C</sub>
</div>
