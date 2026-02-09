## Установка окружения


## PHP 8.4
**[Инструкция по установке PHP под разные платформы с официального сайта](https://www.php.net/manual/ru/install.php)**

### Установка на Unix-системы
0. Выберите пакетный менеджер своего дистрибутива. Мы будем рассматривать установку через `apt`
0. Добавьте репозиторий для скачивания нужной версии `php`
    ```
    sudo apt install software-properties-common
    sudo add-apt-repository ppa:ondrej/php
    ```
0. Установите `php v8.4`
    ```
    sudo apt update
    sudo apt install php8.4 php8.4-cli php8.4-mbstring php8.4-xml php8.4-pgsql php8.4-curl php8.4-zip
    ```
Тут устанавливаем кроме основного PHP ещё и самые частые расширения

### Установка на macOS
1. Установите `brew` - https://docs.brew.sh/Installation

   Apple Silicon M1 - `cd /opt/`

   macOS Intel - `cd /usr/local/`

   ```
   mkdir homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew
   ```

0. Установите `php v8.4` вместе с расширениями 
   ```
   brew install php@8.4
   ```
0. Проставьте symlink
   ```
   cd homebrew/opt/
   brew link --force --overwrite php@8.4
   ```

### Установка в системах Windows

0. Скачайте `php v8.4` с официального сайта http://windows.php.net/download. Для данного курса рекомендуется версия Non Thread Safe, т.к. мы используем встроенный сервер.
0. Распакуйте архив в удобную папку (например, c:\php)
0. Проверьте
    ```
    cd c:\php
    php -v
    ```
0. Пропишите переменные окружения
    - Перейдите в настройки системы (панель управления-система, либо правой кнопкой по "Компьютер" - свойства)
    - Дополнительные параметры системы->переменные среды
    - В "системных переменных" найти PATH, изменить
    - Добавить через ; "c:\php", сохранить

   ![Пропишите переменную окружения php](assets/php_path_win.png)

#### Проверка установки PHP
```php -v```


## Composer

Установка [composer](https://getcomposer.org/download/).

#### Проверка установки composer

- перейти в проект
```
cd /{yourPathToProject}/PHP-Base-Course-Admin
```
- запустить
```
composer install
```
## Установка postgresql

- https://www.enterprisedb.com/downloads/postgres-postgresql-downloads - скачиваем последнюю версию
- при установке, locale выбираем English
- добавляем путь до директории с кластерами(bin) в переменную среды, например C:\PostgreSQL\14\bin
- пробуем зайти под пользователем postgres, пишем в терминале: psql -U postgres 