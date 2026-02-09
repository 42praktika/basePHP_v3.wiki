## Введение в PHP

`PHP` (англ. PHP: Hypertext Preprocessor) - скриптовый язык, используемый для разработки веб-приложений.
`PHP` является одним из самых распространённых языков программирования для создания динамических веб-приложений.

В рейтинге TIOBE по популярности языков программирования `PHP` держится в топ-20 (в январе 2026 года находился на 15-м месте)

![img.png](Assets/img.png)

Среди языков веб-бэкенда по данным W3Techs PHP много лет надёжно удерживает первое место и остаётся самым распространённым серверным языком программирования на подавляющем большинстве сайтов (хотя доля постепенно снижается)

![img_1.png](Assets/img_1.png)

## Особенности PHP
- Это интерпретируемый язык
- Скрипты `PHP` исполняются на сервере, а результат возвращается в браузер как простой HTML или любой другой нужный формат (например, JSON)
- `PHP`-файлы содержат HTML, JS, CSS, SQL, текст, PHP-код
- Совместим со всеми серверами (Nginx, Apache, IIS и т.д.)
- Поддерживает большинство БД "из коробки", для остальных есть сторонние расширения

## Что может PHP?
- генерировать динамическое содержимое страницы
- создавать, открывать, читать, записывать и удалять файлы на сервере
- собирать данные формы
- отправлять и получать файлы cookie
- читать, добавлять, удалять, изменять данные БД
- шифровать данные и т.д.

## Почему стоит выбрать PHP?

- `PHP` используется как основной или вспомогательный язык Facebook, VK, Wikipedia, Ted, BlaBlaCar, Avito, Badoo и т.д.
- на `PHP` написаны популярные системы управления контентом (CMS): **WordPress, Joomla!, Drupal**
- регулярный выход новых версий `PHP`
    - версия 7 - 2015 года - существенное улучшение производительности и расходования памяти
    - версия 7.4 - 2019 год - добавлены типизированные свойства и стрелочные функции [Подробнее](https://www.php.net/manual/ru/migration74.new-features.php#migration74.new-features.core.typed-properties)
    - версия 8.0 - 2020 год - поддержка union-типов, [JIT-компиляция](https://ru.wikipedia.org/wiki/JIT-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F) и атрибуты (также известны как аннотации)
    - версия 8.1 - 2021 год - добавлен новый тип enum, readonly-свойства классов, улучшение производительности и т.д.
    - версия 8.2 - 2022 год - readonly для классов целиком, новый генератор случайных чисел (объектный и лучше, чем старые), константы в трейтах и т.д.
    - версия 8.3 - 2023 год - типизированные константы классов, динамическое обращение к константам классов, глубокое клонирование readonly-свойств класса и т.д.
    - версия 8.4 - 2024 год - новые встроенные функции, хуки свойств: set/get, ленивые объекты и многое другое.
    - версия 8.5 - 2025 год - Pipe-оператор |>, модуль URI для работы с URL, новый синтаксис clone()
- медианная зарплата в России - 230 тысяч рублей (по данным getmach.ru)
  [![](https://github.com/user-attachments/assets/7de035d0-2bef-4c68-8147-e0d66b7af797)](https://getmatch.ru/salaries/php)

## Benchmarks (2020 - PHP 8.0, PHP 7.4)

[![PYPL](Assets/benchmark.png)](https://habr.com/ru/post/532432/)

## Где запускать PHP?

- IDE:
  - [PhpStorm](https://www.jetbrains.com/help/phpstorm/installation-guide.html)  
  - [Visual Studio Code](https://code.visualstudio.com/docs/languages/php)
- Реже, но тоже можно:
  - [Visual Studio](https://visualstudio.microsoft.com/)
  - [Dreamweaver](https://helpx.adobe.com/dreamweaver/get-started.html)
   
- Редакторы кода:
  - Для любых OS:
    - [Sublime Text](https://www.sublimetext.com/)
    
  - Для Windows:
    - [Notepad++](https://notepad-plus-plus.org/)
    
  - Для Linux:
    - [Vim](https://www.vim.org/) / [Neovim](https://neovim.io/)
    - [GNU Emacs](https://www.gnu.org/software/emacs/)
    
  - Для macOS: 
    - [BBEdit](https://www.barebones.com/products/bbedit/)
    
- Песочницы:
  - https://sandbox.onlinephpfunctions.com/
  - Scratch files в вашей IDE (например, в PhpStorm https://www.jetbrains.com/help/phpstorm/scratches.html)

### Дополнительная литература:
1. [Особенности работы PHP интерпретатора](https://ru.wikipedia.org/wiki/PHP#%D0%9E%D1%81%D0%BE%D0%B1%D0%B5%D0%BD%D0%BD%D0%BE%D1%81%D1%82%D0%B8_%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BF%D1%80%D0%B5%D1%82%D0%B0%D1%82%D0%BE%D1%80%D0%B0)