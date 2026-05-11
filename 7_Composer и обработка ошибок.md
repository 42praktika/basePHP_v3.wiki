# Composer и обработка ошибок

## Разминка

* Что такое PSR-4 и для чего он нужен?
* Как зарегистрировать собственную функцию автозагрузки классов?
* Что такое пространство имён и как оно связано с автозагрузкой?
* В чём разница между require и require_once?
* Предположим, у вас есть класс App\Services\PaymentService. Какой путь к файлу ожидается по PSR-4, если базовое пространство App\ маппится на src/?

## Теория 1: Composer и структура приложения

### Что такое Composer?

**Composer** — это менеджер зависимостей для PHP, но он выполняет и другие важные функции. По сути, Composer можно использовать как некое ядро проекта, собирающее всё воедино. Он позволяет:

* Подключать сторонние библиотеки (пакеты) одной командой
* Автоматически генерировать PSR-4 автозагрузку для вашего кода и для зависимостей
* Управлять версиями пакетов
* Обновлять зависимости

Начнём с автозагрузки. Скорее всего, наш проект будет использовать какие-то внешние библиотеки. Каждая из них содержит какие-то классы в своих пространствах имён и нужны отдельные правила для их загрузки. Без Composer мы сделали бы это вручную:

```php
// Ручная автозагрузка — костыль для каждого проекта
spl_autoload_register(function ($class) {
    $prefix = 'App\\';
    $baseDir = __DIR__ . '/src/';
    // ... и так для каждого стороннего пакета
});
```

Если наш проект строится вокруг composer, мы можем не только не заботиться об автозагрузке классов сторонних библиотек - при соблюдении PSR-4 мы можем доверить ему управление автозагрузкой внутренних классов нашего проекта!

### Установка Composer

Можно установить Composer глобально для всей системы, но рекомендуется устанавливать локальную копию (composer распространяется в виде phar - по сути, PHP проекта, запакованного в 1 файл, интерпретатор PHP поддерживает запуск таких пакетов как консольных приложений)

**Через терминал:**

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php composer-setup.php

php -r "unlink('composer-setup.php');"
```

В корне вашего проекта теперь находится актуальный composer.phar. Можно выполнять команды composer так:

`php composer.phar --version`

или создать альяс/пакетный файл

**PhpStorm**

В IDE встроена поддержка composer:

* Откройте настройки: File → Settings (Windows/Linux) или PhpStorm → Preferences (macOS)

* Перейдите в раздел Languages & Frameworks → PHP → Composer

* В поле Composer executable выберите composer.phar

* Установите флажок Download composer.phar from getcomposer.org — IDE сама скачает файл в корень проекта

* В поле PHP interpreter выберите ваш PHP-интерпретатор

* Нажмите OK

После настройки в PhpStorm:

* Tools → Composer → Init Composer — создаст composer.json (о нём дальше)

* Tools → Composer → Install — выполнит php composer.phar install

* Tools → Composer → Add Dependency... — добавит новый пакет

**VS Code**

Можно использовать встроенный терминал или расширение composer-php, добавляющее команды Composer в палитру команд. Тут важно чтобы php был верно сконфигурирован в системе (можно проверить, введя в консоли php -v)

### Файл composer.json

Это главный конфигурационный файл Composer. Минимальный пример:

```json
{
    "name": "your-name/semester-project",
    "description": "Мой семестровый проект",
    "type": "project",
    "require": {
        "php": ">=8.1"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

Ключевые секции:

* name - название проекта, всегда в формате вендор/название
* require - зависимости, и требуемые внешние модули, и требования к среде выполнения (в примере - требование к версии интерпретатора)
* require-dev - зависимости на время разработки, которые не нужны в проде (всякие генераторы кода, тесты, инструменты отладки и т.д.)
* autoload - мы используем PSR-4, но вообще говоря есть и другие варианты правил автозагрузки

### Основные команды Composer

Буду считать, что вы настроили альяс, если нет, просто вместо `composer` в примерах подставляйте `php composer.phar`

* `composer install` - устанавливает зависимости. Конкретные версии фиксируются в composer.lock, если этот файл уже есть - устанавливаются в точности те версии, которые там есть (даже если есть более новые)
* `composer update` - обновляет зависимости до последних версий, удовлетворяющих `composer.json`
* `composer dump-autoload` - перегенерирует автозагрузчик (нужно при изменении секции autoload в конфиг)
* `composer remove vendor/package` - удаление пакета

### Автозагрузка через Composer

После выполнения `composer dump-autoload` создастся файл
`vendor/autoload.php` - точка входа для автозагрузки

Этот файл нужно подключить в проекте (обычно это делают во фронтэнд-контроллере, index.php):

```php
<?php
// public/index.php
require_once __DIR__ . '/../vendor/autoload.php';

// Теперь все классы App\* будут загружаться автоматически
$user = new App\Models\User();
$controller = new App\Controllers\HomeController();
```

Если в конфиге всё как в примере выше, классы должны лежать внутри `src/`

### Полезные пакеты для веб-приложений

* `symfony/var-dumper` - красивый аналог var_dump, добавляет функции `dump()` и `dd()`
* `monolog/monolog` - гибкая и универсальня реализация логирования
* `vlucas/phpdotenv` - работа с конфигом в формате `.env`

Пример установки:

`composer require symfony/var-dumper`

### .gitignore для Composer

Все зависимости устанавливаются в папку vendor. Эту папку, как и бинарник composer.phar хранить в гите не надо, поэтому обязательно нужно убеждаться, что в .gitignore  присутствуют строки:

```
/vendor/
composer.phar
```

При разворачивании вашего приложения другие разработчики сами могут выполнить `composer install` и у них зависимости установятся сами (не забудьте закоммитить в гит composer.json и composer.lock!)

### Структура приложения с Composer

Примерная структура вашего приложения будет выглядеть так:

* `project/` - или любое другое название - корень вашего проекта
  * `public/` - статика и фронтэнд контроллер
    * `index.php` - не забываем подключить `vendor/autoload.php`
    * `assets/` - CSS, JS, изображения и любая другая статика
  * `src/` - ваш код, корень пространства имён `App\`
    * `Controllers/` - обработка http запросов
    * `Core/` - роутер, базовый контроллер и другие общие классы
    * `Models/` - модели
    * `Services/` - классы, которые отвечают за бизнес-логику
  * `vendor/` - сторонние пакеты и служебные файлы composer
  * .gitignore
  * composer.json
  * composer.lock
  * composer.phar

### Composer в production

В продакшн среде, где не подразумевается частое изменение кода, устанавливать зависимости нужно командой:

`composer install --no-dev --optimize-autoloader`

Первый флаг нужен чтобы не ставить зависимости из require-dev, второй - чтобы генерировать оптимизированный, но не обновляемый на лету автозагрузчик

## Интерактив

* Что приозойдёт при выполнении `composer install` в проекте, где уже есть `composer.lock`?

* Какую строку правильно будет добавить в index.php чтобы заработала автозагрузка:
  * `require __DIR__ . '/../composer.json';`
  * `require __DIR__ . '/../vendor/composer/autoload_real.php';`
  * `require __DIR__ . '/../vendor/autoload.php';`

* Где хранится код пакетов, установленных через Composer?

* Что нужно сделать после изменения секции autoload в composer.json?
  
* Что нужно сделать чтобы добавить в проект пакет monolog/monolog?

## Теория 2: Ошибки и исключения

### Error vs Exception

В PHP существует 2 основных типа проблем:

* Error: неустранимые ошибки, например, нехватка памяти, синтаксическая ошибка или вызов несуществующей функции

* Exception: исключительные ситуации, которые можно обработать, например, неверные входные данные, недоступный файл или ошибка подключения к БД

Ошибки обычно встроенные в интерпретатор и его расширения, исключения генерирует код на PHP. До PHP 7 существенным отличием было то, что ошибки невозможно перехватить при помощи try-catch, в современном PHP Error реализует интерфейс Throwable (как и базовый Exception) и его часто можно перехватить, но он не является наследником Exception, поэтому перехватывать его нужно отдельно:

```php
// Error (PHP 7+ можно перехватить)
try {
    nonExistentFunction(); // Error: Call to undefined function
} catch (Error $e) {
    echo "Поймали Error: " . $e->getMessage();
}

// Exception (традиционно перехватывается)
try {
    throw new Exception("Что-то пошло не так");
} catch (Exception $e) {
    echo "Поймали Exception: " . $e->getMessage();
}
```

### Настройка отображения ошибок

Несколько параметров конфига php отвечают за отображение ошибок

```ini
; Для разработки
display_errors = On ; отображаем ошибки прямо на странице
error_reporting = E_ALL ; показываем не только ошибки, но и замечания всех уровней
log_errors = On ; записываем ошибки в лог
error_log = /path/to/file ; путь к файлу лога

; Для production
display_errors = Off ; на странице пользователю ошибки не показываем
error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT ; игнорируем устаревшие функции и нарушение строгости типов
log_errors = On 
error_log = /path/to/file 
```

те же параметры можно менять не лету, на уровне скрипта:

```php
// Включить вывод всех ошибок
error_reporting(E_ALL);
ini_set('display_errors', '1');

// Выключить вывод (только логирование)
ini_set('display_errors', '0');
ini_set('log_errors', '1');
ini_set('error_log', __DIR__ . '/logs/php-error.log');
```

Можно задать свою функцию для обработки ошибок, например, можно их переводить в исключения:

```php
set_error_handler(function($level, $message, $file, $line) {
    throw new ErrorException($message, 0, $level, $file, $line);
});
```

### try-catch-finally

```php
try {
    // Код, который может выбросить исключение
    $file = @fopen('config.json', 'r'); //здесь при ошибке открытия должен быть error, 
                                        //но специальной конструкцией мы его подавляем и проверяем сами результат
    if (!$file) {
        throw new RuntimeException("Не удалось открыть файл");
    }
    $content = @fread($file, filesize('config.json')); //если файл не считался - мы это всё равно узнаем в следующей строке и обработаем
    $config = json_decode($content, true, 512, JSON_THROW_ON_ERROR);
} catch (RuntimeException $e) {
    echo "Ошибка файла: " . $e->getMessage();
} catch (JsonException $e) {
    echo "Ошибка JSON: " . $e->getMessage();
} finally {
    // Выполняется всегда (даже если был return в try); закроем файл, он больше не нужен
    if (isset($file) && is_resource($file)) {
        fclose($file);
    }
}
```

**Внимание**: конструкцию @ можно использовать только если точно знаем, что делаем! обычно это делается чтобы обработать ошибку как-то иначе. НИКОГДА не используйте его перед require: он подавит не только ошибку включения файла, но и все ошибки внутри!

Если используется несколько catch, сработает первый, к которому реально выброшенное исключение подойдёт с учётом иерархии наследования (поэтому `catch (Exception)` должен стоять последним)

### Создание своих исключений

Мы можем создавать своих наследников Exception, даже если они ничем не отличаются - это поможет в классификации внутри catch. В рамках проекта, свои ошибки будем хранить в `src/Exceptions/` и, соответственно, в неймспейсе `App\Exceptions`:

```php
<?php
// src/Exceptions/ConfigException.php
namespace App\Exceptions;

class ConfigException extends \Exception
{
    // Можно добавить специфичные методы
    public function getUserFriendlyMessage(): string
    {
        return "Ошибка конфигурации: " . $this->getMessage();
    }
}
```

```php
<?php
// src/Exceptions/ValidationException.php
namespace App\Exceptions;

class ValidationException extends \Exception
{
    private array $errors;
    
    public function __construct(array $errors, string $message = "Ошибка валидации")
    {
        parent::__construct($message);
        $this->errors = $errors;
    }
    
    public function getErrors(): array
    {
        return $this->errors;
    }
}
```

### Логирование ошибок

Вообще для логирования ошибок, как и любого другого логирования, удобно использовать логер по PSR-3 (например, monolog), но можно реализовать и своё логирование ошибок:

```php
// Простое логирование в файл
function logError(string $message, string $level = 'ERROR'): void
{
    $logEntry = sprintf(
        "[%s] %s: %s%s",
        date('Y-m-d H:i:s'),
        $level,
        $message,
        PHP_EOL
    );
    file_put_contents(__DIR__ . '/../logs/app.log', $logEntry, FILE_APPEND); // запись в конец файла одной строкой
}

// Использование
try {
    // какой-то код
} catch (\Exception $e) {
    logError($e->getMessage(), 'EXCEPTION');
    logError($e->getTraceAsString(), 'TRACE');
}
```

## Интерактив 2

* Что будет выведено?

```php
<?php
try {
    throw new Exception("Ошибка!");
} catch (Error $e) {
    echo "Поймали Error";
} catch (Exception $e) {
    echo "Поймали Exception";
}
```

* Что произойдёт при выполнении?

```php
<?php
error_reporting(0);
ini_set('display_errors', '0');
echo $undefinedVariable;
```

* Какой тип исключения нужно указать, чтобы поймать любую ошибку или исключение (PHP 7+)?

```php
<?php
try {
    // какой-то код
} catch (______ $e) {
    echo "Поймали что-то";
}
```

* Что выведет код?

```php
<?php
class MyException extends Exception {}

try {
    throw new MyException("Тест");
} catch (Exception $e) {
    echo "Exception: " . $e->getMessage();
} catch (MyException $e) {
    echo "MyException: " . $e->getMessage();
}
```

* Что выведет код?

```php
<?php
try {
    echo "1";
    return;
    echo "2";
} catch (Exception $e) {
    echo "3";
} finally {
    echo "4";
}
```

## Практика

### Загрузка конфигурации из .env с обработкой ошибок

Необходимо:

* Установить пакет vlucas/phpdotenv (или другой с обработкой .env)
* Реализовать безопасную загрузку конфигурации с обработкой ошибок
* Создать свои классы исключений
* Логировать все пойманные ошибки

Рекомендуется сразу сделать класс загрузки конфигурации App\Core\Config. Ошибки загрузки конфигурации - это, например, отсутствие файла конфига или отсутствие в нём обязательных параметров.

Пример файла .env:

```
APP_NAME="Мой проект"
APP_ENV=dev
APP_DEBUG=true

DB_HOST=localhost
DB_NAME=myapp
DB_USER=root
DB_PASS=secret
```

Место логов в структуре проекта - /runtime/logs

## Домашнее задание

Миграция семестрового проекта на Composer, добавление загрузки конфига, логирования и обработки ошибок

Требования:

* Настроить автозагрузку в composer.json
* Использовать любой модуль для работы с конфигом (например, `vlucas/phpdotenv`), конфиг можно реализовать не в .env, а в любом текстовом формате: json, xml, yaml, ini и т.д.
* Использовать любой модуль для логов (например, `monolog/monolog`) и реализовать запись всех ошибок (в среде dev или при включенном debug есть смысл писать в лог избыточную информацию). Лог должен содержать время ошибки, степень серьёзности и сообщение
* Реализовать классы исключений - исходя из логики вашего проекта, использовать их везде, где могут возникнуть неожиданные результаты и ошибки
* При критических ошибках реализовать возврат кодов 5** и соответствующих страниц с сообщениями для пользователей
