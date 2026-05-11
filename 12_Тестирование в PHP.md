# Тестирование в PHP

## Разминка

<details>
<summary>Вопрос 1</summary>
Что такое PSR-3 и какие уровни логирования вы знаете?
</details>
<details>
<summary>Вопрос 2</summary>
В чём разница между `Error` и `Exception` в PHP?
</details>
<details>
<summary>Вопрос 3</summary>
Что делает оператор `|>` в PHP 8.5?
</details>
<details>
<summary>Вопрос 4</summary>
Какой стандарт PSR описывает автозагрузку классов через Composer?
</details>
<details>
<summary>Вопрос 5</summary>
Что такое middleware в контексте PSR-15?
</details>

## Теория 1

### Зачем нужны тесты?

Разработка без тестов рано или поздно приводит к проблемам:

* Регрессии - исправление одной ошибки порождает проблемы в других местах кода
* Страх рефакторинга - разработчики боятся менять код, потому что не знают, что сломается
* Ручное тестирование - перед каждым релизом нужно вручную проверять всю функциональность
* Долгий онбординг - новому разработчику сложнее понять, что именно должен делать код (тесты тут работают как хорошие комментарии с примерами)

![alt text](Assets/testing.png)

### Пирамида тестирования

Есть разные уровни тестирования, их обычно изображают в виде пирамиды, от самых быстрых и "дешёвых" (внизу) к самым медленным и сложным (наверху):

![alt text](Assets/test_pyramid.png)

1. Юнит-тесты — проверяют отдельные классы/функции в изоляции от всех зависимостей

2. Компонентные тесты — проверяют группу взаимосвязанных классов (компонент) как единое целое

3. Интеграционные тесты — проверяют взаимодействие между компонентами и внешними системами (БД, API, кеш)

4. Тесты API — проверяют HTTP-эндпоинты: статус-коды, заголовки, форматы ответов, маршрутизацию

5. Тесты UI (E2E, End-to-end) — проверяют полные пользовательские сценарии через браузер

6. Ручное тестирование — человек проверяет приложение вручную, ища визуальные и логические дефекты

![integr](Assets/integr_test.png)

### PHPUnit

Стандартом де-факто тестирования в PHP является тестовый фреймворк PHPUnit.

```bash
composer require --dev phpunit/phpunit
```

Обычно тесты хранят в папке `tests/` рядом с `src/`

Пример теста:

```php
<?php 
//tests/EmailTest.php
declare(strict_types=1);

use PHPUnit\Framework\TestCase;

final class EmailTest extends TestCase
{    
    public function testCanBeCreatedFromValidEmail(): void
    {
        $string = 'user@example.com';

        $email = Email::fromString($string);

        $this->assertSame($string, $email->asString());
    }

    public function testCannotBeCreatedFromInvalidEmail(): void
    {
        $this->expectException(InvalidArgumentException::class);

        Email::fromString('invalid');
    }
}
```

Обратите внимание:

1. Обычно модульные тесты для одного класса собираются в класс с названием `<Class>Test` (и, соответственно, находятся в файле  с названием `<Class>Test.php`)
2. Тестовый класс должен наследоваться от PHPUnit\Framework\TestCase
3. Методы, соответствующие отдельным тестам традиционно называются `test<что угодно>()`, хотя это уже и не обязательно (можно явно указать на метод, как на тест, при помощи аттрибута `#[Test]`) не обязательно 1 метод = 1 метод тестируемого класса
4. Тестировать можно как позитивные сценарии (когда ожидаем, что всё будет хорошо), так и негативные (когда ожидаем, что будет исключение)

### Запуск тестов

```bash
# Запуск всех тестов
./vendor/bin/phpunit

# Запуск конкретного файла
./vendor/bin/phpunit tests/UserTest.php

# Запуск с фильтром (по имени теста)
./vendor/bin/phpunit --filter testSetName
```

В Windows тоже работает (для 'testSetName' в PowerShell лучше использовать апострофы) - файл phpunit.bat создаётся автоматически

![all tests passed](Assets/test_passed.png)

Первый вариант запуска ("все тесты") работает только если есть конфиг (по умолчанию - phpunit.xml в текущем каталоге), в котором указано, где хранятся тесты. Простейший пример такого файла:

```xml
<!-- phpunit.xml -->
<?xml version="1.0"?>
<phpunit>
    <testsuites>
        <testsuite name="tests">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
</phpunit>
```

### Assertions (утверждения)

Самая важная концепция PHPUnit - это особые методы класса TestCase, начинающиеся на assert - они присутствуют в большинстве тестов. В PHPUnit их несколько десятков.

#### Базовые утверждения

```php
<?php
class ExampleTest extends TestCase
{
    public function testBasicAssertions(): void
    {
        // Равенство (==)
        $this->assertEquals(4, 2 + 2);
        $this->assertEquals('Hello', 'Hello');
        
        // Строгое равенство (===)
        $this->assertSame(4, 2 + 2);
        $this->assertSame('4', '4');
        
        // Неравенство (!=)
        $this->assertNotEquals(5, 2 + 2);
        
        // Истина/ложь
        $this->assertTrue(true);
        $this->assertFalse(false);
        
        // Null
        $this->assertNull(null);
        $this->assertNotNull('value');
        
        // Пустота
        $this->assertEmpty([]);
        $this->assertNotEmpty([1, 2, 3]);
        
        // Тип данных
        $this->assertIsString('hello');
        $this->assertIsInt(42);
        $this->assertIsArray([1, 2]);
        
        // Экземпляр класса
        $this->assertInstanceOf(User::class, $user);
    }
}
```

Все их можно заменить на assertEquals, но использование правильных тестов делает тест значительно более читаемым

#### Работа с массивами

```php
<?php
class ArrayTest extends TestCase
{
    public function testArrayAssertions(): void
    {
        $array = ['a' => 1, 'b' => 2, 'c' => 3];
        
        // Содержит ключ
        $this->assertArrayHasKey('b', $array);
        
        // Содержит значение
        $this->assertContains(2, $array);
        
        // Количество элементов
        $this->assertCount(3, $array);        
        
    }
}
```

Можно и целиком сравнивать массивы через assertEquals - должны совпасть все ключи и значения

#### Исключения

```php
<?php
class ExceptionTest extends TestCase
{
    public function testException(): void
    {
        // Ожидаем исключение
        $this->expectException(InvalidArgumentException::class);
        $this->expectExceptionMessage('Имя не может быть пустым');
        
        // Код, который должен выбросить исключение
        $user = new User();
        $user->setName('');
    }
}
```

### Жизненный цикл тестов

Жизненный цикл тестов состоит из 6 опциональных методов, которые можно переопределить в тестовом классе. Эти методы называют ещё шаблонными методами, потому что они создают фиксированные условия выполнения (фикстуры) для каждого теста (например, одинаково заполняют поля тестируемого класса).

```php
<?php
class DatabaseTest extends TestCase
{
    private PDO $connection;
    
    // Выполняется перед КАЖДЫМ тестом
    protected function setUp(): void
    {
        $this->connection = new PDO('sqlite::memory:');
        $this->connection->exec("CREATE TABLE users (id INTEGER, name TEXT)");
    }
    
    // Выполняется после КАЖДОГО теста
    protected function tearDown(): void
    {
        $this->connection = null;
    }
    
    // Выполняется один раз перед ВСЕМИ тестами класса
    public static function setUpBeforeClass(): void
    {
        // Создание тяжёлых ресурсов
    }
    
    // Выполняется один раз после ВСЕХ тестов класса
    public static function tearDownAfterClass(): void
    {
        // Очистка тяжёлых ресурсов
    }
    
    //  Выполняется после setUp, но перед самим тестом; при провале тест считается проваленным
    protected function assertPreConditions(): void
    {
        $this->assertTrue($this->object->isReady());
    }

    // Выполняется после теста, но перед tearDown; при провале тест считается проваленным
    protected function assertPostConditions(): void
    {
        $this->assertFalse($this->object->hasErrors());
    }

    public function testInsert(): void
    {
        // Используем $this->connection
    }

    
}
```

## Интерактив 1

1. Какая проблема возникает, когда разработчик боится менять код, потому что не знает, что сломается?
2. Какой уровень тестирования проверяет отдельные классы или функции в изоляции от всех зависимостей?
3. Что выведет этот тест?

    ```php
    public function testDivision(): void
    {
        $result = 10 / 3;
        $this->assertEquals(3.33, $result);
    }
    ```

4. Что нужно добавить в тестовый класс, чтобы он заработал?

   ```php
   final class EmailTest
    {    
        public function testCanBeCreated(): void
        {
            $email = Email::fromString('user@example.com');
            $this->assertSame('user@example.com', $email->asString());
        }
    }
   ```

## Теория 2

### Атрибуты

Начиная с PHPUnit 10, использовавшиеся до этого PHPDoc-аннотации заменяются на PHP-атрибуты (конечно, при условии, что наш код уже на PHP 8.*) PHPUnit 11 аннотации признаны устаревшими, в PHPUnit 12 - удалены. В рамках курса мы рассмотрим только атрибуты.
Все атрибуты находятся в неймспейсе `PHPUnit\Framework\Attributes\`

`#[Test]` - позволяет создавать тестовые методы, которые не начинаются на test:

```php
#[Test]
public function userCanRegister(): void
{
    // Тест
}
```

Аналогично, вместо шаблонных методов setUp(), tearDown() и их статических версий можно использовать свои методы и помечать их соответствующими атрибутами: `#[Before]`, `#[After]`, `#[BeforeClass]`, `#[AfterClass]`. Аналогично работают `#[PreCondition]` и `#[PostCondition]`

`#[DataProvider]` - позволяет задать источник данных для теста. Это удобно, когда нужно провести много однотипных тестов с разными входными данными. Источником данных может выступать массив или любой другой итератор (например, можно брать данные для теста из файла или базы данных):

```php
#[Test] //для читаемости можно добавлять даже к тестам, которые начинаются на test
#[DataProvider('additionProvider')] //указываем метод, возвращающий массивы с нужным количеством элементов
public function testAdd(int $a, int $b, int $expected): void
{
    $this->assertEquals($expected, $a + $b);
}

public static function additionProvider(): iterable
{
    return [
        [1, 1, 2],
        [2, 3, 5],
    ];
}
```

Можно использовать и ассоциативные массивы, это облегчит чтение результатов тестов.

`#[Depends]` - задаёт зависимость между тестами. Возвращаемый результат теста будет использован как входные данные в зависимом. Если провалился тест, от которого данный тест зависим, сам тест даже не будет выполняться (в выводе будет помечен как пропущенный).

```php
#[Test]
public function testCreateUser(): User
{
    $user = new User('Иван');
    $this->assertNotNull($user);
    return $user;
}

#[Test]
#[Depends('testCreateUser')]
public function testUpdateUser(User $user): void
{
    $user->setName('Петр');
    $this->assertEquals('Петр', $user->getName());
}
```

`#[Group]` - позволяет группировать тесты для выборочного запуска.

```php
#[Test]
#[Group('database')]
#[Group('slow')]
public function testComplexQuery(): void
{
    // Тест, работающий с БД
}
```

Для работы с группами в консоли, можно использовать опции `--list-groups`, `--group <name>`, `--exclude-group <name>`

Есть множество других атрибутов, о некоторых из них узнаем из соответствующих разделов.

### Изоляция тестирования

Чтобы написать модульные тесты для класса, зависящего от других классов, нужно изолировать класс от реальных зависимостей:

```php
<?php
class UserController
{
    public function __construct(
        private UserRepository $repository,
        private LoggerInterface $logger
    ) {}
    
    public function getUser(int $id): ?User
    {
        $this->logger->info("Getting user $id");
        return $this->repository->find($id);
    }
}
```

Если мы будем использовать реальный UserRepository, тест будет медленным (из-за работы с БД), ненадёжным (если бд недоступна - тест не должен проваливаться) и не модульным (по сути тест становится интеграционным).
Решение - использовать Mock-объекты (или более простые Stub-объекты, заглушки), особые сущности PHPUnit, которые ведут себя как нужный класс-зависимость:

```php
<?php
class UserControllerTest extends TestCase
{
    public function testGetUser(): void
    {
        // Создаём заглушку для репозитория
        $repository = $this->createMock(UserRepository::class);
        
        // Настраиваем: при вызове find(1) вернуть объект User
        $user = new User('Иван', 'ivan@example.com');
        $repository->expects($this->once()) //ожидает что его вызовут ровно 1 раз
            ->method('find')
            ->with(1)
            ->willReturn($user);
        
        // Создаём заглушку для логгера
        $logger = $this->createMock(LoggerInterface::class);
        $logger->expects($this->once())
            ->method('info')
            ->with('Getting user 1');
        
        // Создаём контроллер с заглушками
        $controller = new UserController($repository, $logger);
        
        // Выполняем тест
        $result = $controller->getUser(1);
        
        // Проверяем результат
        $this->assertSame($user, $result);
    }
}
```

Метод `expects()` задаёт ожидания для mock-объекта, которые позволяют проверить, работает ли класс с зависимостью так, как мы думаем. Кроме $this-once() из примера, ещё можно задать:

* $this->never() - Метод не будет вызван
* $this->exactly(3) - Метод будет вызван ровно 3 раза
* $this->atLeastOnce() - Метод будет вызван хотя бы 1 раз
* $this->any() - Метод может быть вызван любое количество раз

**Внимание**: моки для каждого теста должны быть свои, иначе ожидания могут накапливаться!
Если ожидания для нас не важны, вместо Mock можно использовать Stub, всё остальное выглядит так же.

Возвращение значений:

```php
<?php
// Вернуть значение
$mock->method('getName')->willReturn('Иван');

// Вернуть значение из массива (последовательно)
$mock->method('getValue')->willReturnOnConsecutiveCalls(1, 2, 3);

// Вернуть значение на основе аргументов
$mock->method('calculate')->willReturnCallback(
    fn($a, $b) => $a + $b
);

// Выбросить исключение
$mock->method('save')->willThrowException(new DatabaseException());
```

![mock](Assets/mock_user.png)

### Интеграционные тесты

В принципе, единственное отличие в том, что используется группа взаимосвязанных классов

```php
<?php
class UserRepositoryIntegrationTest extends TestCase
{
    private PDO $connection;
    private UserRepository $repository;
    
    protected function setUp(): void
    {
        // Используем тестовую БД (SQLite в памяти)
        $this->connection = new PDO('sqlite::memory:');
        $this->connection->exec("
            CREATE TABLE users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                email TEXT UNIQUE NOT NULL
            )
        ");
        
        $this->repository = new UserRepository($this->connection);
    }
    
    public function testSaveAndFind(): void
    {
        $user = new User('Иван', 'ivan@example.com');
        
        $this->repository->save($user);
        $savedId = $user->getId();
        
        $found = $this->repository->find($savedId);
        
        $this->assertNotNull($found);
        $this->assertEquals('Иван', $found->getName());
    }
}
```

### Тестирование веб-приложений

#### Тестирование контроллеров с PSR-7

Вот тут мы как раз используем то, что мы создаём правильные контроллеры, работающие с объектами PSR-7, а не с суперглобальными массивами:

```php
<?php
use GuzzleHttp\Psr7\ServerRequest;
use GuzzleHttp\Psr7\Response;

class UserControllerTest extends TestCase
{
    public function testCreateUser(): void
    {
        // Создаём PSR-7 запрос с POST-данными
        $request = new ServerRequest('POST', '/users');
        $request = $request->withParsedBody([
            'name' => 'Иван',
            'email' => 'ivan@example.com'
        ]);
        
        $controller = new UserController();
        $response = $controller->create($request);
        
        $this->assertEquals(201, $response->getStatusCode());
        
        $body = json_decode((string)$response->getBody(), true);
        $this->assertEquals('Иван', $body['name']);
    }
}
```

#### Тестирование API при помощи HttpClient

Тут мы поднимаемся уже на 4-й уровень пирамиды. Используем компонент фреймворка Symfony:

```bash
composer require --dev symfony/http-client
```

```php
<?php
use Symfony\Component\HttpClient\HttpClient;

class ApiTest extends TestCase
{
    private HttpClient $client;
    
    protected function setUp(): void
    {
        // Запускаем встроенный сервер в фоне перед тестами и указываем его URI
        $this->client = HttpClient::create([
            'base_uri' => 'http://localhost:8042',
        ]);
    }
    
    public function testGetUser(): void
    {
        $response = $this->client->request('GET', '/api/users/1');
        
        $this->assertEquals(200, $response->getStatusCode());
        
        $data = $response->toArray();
        $this->assertArrayHasKey('name', $data);
    }
}
```

### Покрытие кода тестами (Code Coverage)

PHPUnit может генерировать отчёт о том, какой процент кода покрыт тестами. Чтобы этот функционал был доступен, в php.ini должен быть подключен [XDebug](https://xdebug.org/docs/install)

```bash
./vendor/bin/phpunit --coverage-html coverage/
```

Настроить Code Coverage можно в phpunit.xml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit bootstrap="vendor/autoload.php">
    <testsuites>
        <testsuite name="Project Tests">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
    
    <source>
        <include>
            <directory>src</directory>
        </include>
        <exclude>
            <directory>src/Exceptions</directory>
        </exclude>
    </source>
</phpunit>
```

## Интерактив 2

1. Какой атрибут нужно добавить, чтобы метод считался тестом, если его название не начинается с test?
2. Что произойдёт при выполнении этого теста?

   ```php
   #[Test]
    public function testCreateUser(): User
    {
        $user = new User('Иван');
        $this->assertEquals('Иван', $user->getName());
        return $user;
    }

    #[Test]
    #[Depends('testCreateUser')]
    public function testUpdateUser(User $user): void
    {
        $user->setName('Петр');
        $this->assertEquals('Петр', $user->getName());
    }
   ```

3. Почему этот тест упадёт?

    ```php
    $repository = $this->createMock(UserRepository::class);
    $repository->expects($this->once())
        ->method('find')
        ->with(1)
        ->willReturn($user);

    $controller = new UserController($repository);
    $result = $controller->getUser(2);  // Ищем пользователя с ID = 2
    ```

4. Какой тип теста нужно написать, чтобы проверить, что данные действительно сохраняются в базу данных?
5. Пройдёт ли этот тест?

    ```php
    #[Test]
    public function testMockExpectations(): void
    {
        $mock = $this->createMock(Logger::class);
        $mock->expects($this->exactly(2))
            ->method('log');
        
        $mock->log('first');        
    }
    ```

## Практика

Дана реализация класса User:

```php
<?php
// src/User.php
namespace App;

class User
{
    private int $id;
    private string $name;
    private string $email;
    private array $roles = [];
    
    public function __construct(string $name, string $email)
    {
        $this->setName($name);
        $this->setEmail($email);
    }
    
    public function getId(): int
    {
        return $this->id;
    }
    
    public function setId(int $id): void
    {
        if ($id <= 0) {
            throw new \InvalidArgumentException('ID must be positive');
        }
        $this->id = $id;
    }
    
    public function getName(): string
    {
        return $this->name;
    }
    
    public function setName(string $name): void
    {
        if (strlen($name) < 2) {
            throw new \InvalidArgumentException('Name must be at least 2 characters');
        }
        $this->name = $name;
    }
    
    public function getEmail(): string
    {
        return $this->email;
    }
    
    public function setEmail(string $email): void
    {
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            throw new \InvalidArgumentException('Invalid email format');
        }
        $this->email = $email;
    }
    
    public function addRole(string $role): void
    {
        if (!in_array($role, ['admin', 'editor', 'viewer'])) {
            throw new \InvalidArgumentException('Invalid role');
        }
        if (!in_array($role, $this->roles)) {
            $this->roles[] = $role;
        }
    }
    
    public function hasRole(string $role): bool
    {
        return in_array($role, $this->roles);
    }
    
    public function getRoles(): array
    {
        return $this->roles;
    }
    
    public function isAdmin(): bool
    {
        return $this->hasRole('admin');
    }
}
```

Нужно написать тесты для всех методов класса:

1. Тестирование конструктора и геттеров
2. Тестирование сеттеров с валидацией (ожидание исключений)
3. Тестирование ролей (добавление, проверка, дубликаты)
4. Использовать data provider для тестирования email-валидации

## Домашнее задание

Тестирование семестрового проекта. Минимальные требования:

* 5 модульных тестов (использовать data provider хотя бы в 1)
* 3 Интеграционных теста (тестировать БД с SQLite in-memory)
* 2 теста контроллеров (использовать mock-объекты для зависимостей, проверять HTTP-ответы и статусы)
* Сгенерировать отчёт о покрытии (для основных классов добиться покрытия не менее 70%)
