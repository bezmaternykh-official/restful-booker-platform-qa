# Restful-Booker-Platform · Спецификация тестового окружения

**[QA-001](https://github.com/bezmaternykh-official/restful-booker-platform-qa/issues/1) · Windows 11 · PowerShell · Docker Compose · 26.12.2026**

[Сайт](http://localhost/) · [Административная панель](http://localhost/admin) · [Swagger Booking](http://localhost/api/booking/swagger-ui/index.html) · [Все сервисы](#7-адреса-сервисов)

> **Первый запуск.** Сначала Maven собирает шесть исполняемых JAR-файлов. Затем Docker Compose собирает образы и запускает семь контейнеров. Если стенд уже собран, перейдите к [управлению окружением](#9-управление-окружением).

## Содержание

| Подготовка | Работа со стендом |
|---|---|
| [1. Назначение](#1-назначение) | [6. Развёртывание](#6-развёртывание) |
| [2. Версия приложения](#2-версия-приложения) | [7. Адреса сервисов](#7-адреса-сервисов) |
| [3. Ресурсы](#3-ресурсы) | [8. API-документация](#8-api-документация) |
| [4. Программное обеспечение](#4-программное-обеспечение) | [9. Управление окружением](#9-управление-окружением) |
| [5. Архитектура](#5-архитектура) | [10. Данные и ограничения](#10-данные-и-ограничения) |
| [Источники](#источники) | [11. Диагностика](#11-диагностика) |

## 1. Назначение

Инструкция помогает развернуть на Windows локальную систему бронирования гостиничных номеров, открыть оба веб-интерфейса и найти документацию шести API. Команды рассчитаны на PowerShell и Docker Desktop с Linux-контейнерами.

**Состояние на 26.12.2026.** В выводе `docker compose ps` все семь контейнеров имели статус `Up`.

## 2. Версия приложения

| Параметр | Зафиксированное значение |
|---|---|
| Исходный код | [mwinteringham/restful-booker-platform](https://github.com/mwinteringham/restful-booker-platform) |
| Ветка при развёртывании | `trunk`, отслеживает `origin/trunk` |
| Коммит исходного кода | [`2069ba1c622c7327395d329eccdbe4e8ea90349f`](https://github.com/mwinteringham/restful-booker-platform/tree/2069ba1c622c7327395d329eccdbe4e8ea90349f) |
| Рабочее дерево | По выводу `git status` локальных изменений нет |
| Репозиторий документации | [bezmaternykh-official/restful-booker-platform-qa](https://github.com/bezmaternykh-official/restful-booker-platform-qa) |

## 3. Ресурсы

Значения описывают одну рабочую конфигурацию. Минимальные требования к аппаратному обеспечению отдельно не определялись.

| Ресурс | Рабочая станция | Docker Engine |
|---|---|---|
| Процессор | Intel Core i5-12450H | Доступно 12 логических процессоров |
| Оперативная память | 16 ГБ | Доступно 7,602 ГиБ |
| Среда | Windows 11 | Linux, x86_64, WSL 2 |
| Контекст Docker | `desktop-linux` | Docker Desktop |

## 4. Программное обеспечение

| Компонент | Версия на стенде | Как проверить |
|---|---|---|
| Windows 11 | 26H2 | `winver` |
| Docker Desktop | 4.87.0 | Меню Docker Desktop → About |
| Docker Engine и CLI | 29.7.2 | `docker version`, разделы Server и Client |
| Docker Compose | v5.4.0 | `docker compose version` |
| Git | 2.55.0.windows.3 | `git --version` |
| JDK | 26.0.2.1 по описанию стенда | `java -version`, `javac -version` и `mvn -version` |
| Apache Maven | 3.9.14 | `mvn -version` |
| Node.js | 24.18.0 | `node -v` |
| npm | 11.16.0 | `npm.cmd -v` |
| Google Chrome | 159.0.8154.113 | `chrome://version` |

**Основание для выбора версий.** В [README проекта][readme] указаны JDK 26 или выше, Maven 3.9.14, Node.js 24.14.1 и npm 11.11.0.

## 5. Архитектура

Docker Compose запускает веб-приложение Assets и шесть серверных сервисов. Assets обслуживает гостевой сайт и панель администратора. Серверная часть использует Java и Spring Boot. При обращении к API компоненты обмениваются данными по HTTP в формате JSON.

| Сервис Compose | Ответственность |
|---|---|
| `rbp-assets` | Предоставляет интерфейс на React и Next.js, обрабатывает запросы интерфейса и проксирует API |
| `rbp-room` | Хранит и изменяет сведения о номерах и их характеристиках |
| `rbp-booking` | Создаёт, возвращает, изменяет и удаляет бронирования |
| `rbp-auth` | Обрабатывает вход, выход и проверку токена |
| `rbp-branding` | Управляет описанием отеля, контактными данными и оформлением сайта |
| `rbp-message` | Принимает обращения гостей и предоставляет их административной панели |
| `rbp-report` | Формирует данные для отчётов по бронированиям |

## 6. Развёртывание

### 6.1. Подготовить компьютер

1. Установите [Git](https://git-scm.com/downloads/win), [JDK 26](https://jdk.java.net/archive/), [Maven](https://maven.apache.org/install.html) и [Node.js 24 с npm](https://nodejs.org/en/download). Укажите каталог JDK в `JAVA_HOME`. Добавьте каталоги `bin` JDK и Maven в `Path`.
2. Установите [Docker Desktop для Windows](https://docs.docker.com/desktop/setup/install/windows-install/) с поддержкой WSL 2. Запустите Docker Desktop и дождитесь запуска Linux-движка.
3. Для первой сборки обеспечьте доступ к GitHub, Maven Central, реестру npm и Docker Hub. Порты `80`, `3000`, `3001`, `3002`, `3004`, `3005` и `3006` должны быть свободны.
4. Откройте новое окно PowerShell и проверьте инструменты.

```powershell
git --version
java -version
javac -version
mvn -version
node -v
npm.cmd -v
docker compose version
docker info
```

Продолжайте, если все команды отработали, Maven видит JDK 26, а `docker info` выводит раздел `Server` с `OSType: linux`. При ошибках перейдите к [диагностике](#11-диагностика).

### 6.2. Клонирование проекта

```powershell
cd Путь_папки_для_клонирования
git clone https://github.com/mwinteringham/restful-booker-platform.git
cd .\restful-booker-platform
```

### 6.3. Собрать приложение

```powershell
mvn clean install -DskipTests
```

Дождитесь `BUILD SUCCESS` в конце вывода. Параметр `-DskipTests` пропускает выполнение тестов Maven Surefire.

Проверить в каталоге `target`, что появились в каждом серверном модуле исполняемый JAR-файл.

```powershell
cd Путь_до_проекта

foreach ($module in 'auth','booking','branding','message','report','room') {
    $jar = ".\$module\target\restful-booker-platform-$module-*-exec.jar"
    if (-not (Test-Path -Path $jar -PathType Leaf)) {
        throw "Не найден файл $jar"
    }
    Get-ChildItem -Path $jar | Select-Object FullName
}
```

Если сборка завершилась с ошибкой или файла нет, устраните причину до запуска Docker. Создание пустой папки `target` не заменяет сборку.

### 6.4. Собрать образы и запустить контейнеры

```powershell
docker compose config --services
docker compose up -d --build
docker compose ps -a
docker compose images
```

Первая команда показывает сервисы из конфигурации. Флаг `--build` запускает сборку образов, `-d` оставляет контейнеры работать в фоне. Запуск Java-приложений может занять дополнительное время.

### 6.5. Определить готовность стенда

| Что посмотреть | Признак готовности |
|---|---|
| `docker compose ps -a` | Все семь сервисов из раздела 5 имеют статус `Up`. Нет циклических перезапусков |
| [Гостевой сайт](http://localhost/) | Загружается главная страница отеля |
| [Панель администратора](http://localhost/admin) | Открывается форма входа или панель при активной сессии |
| [Документация API](#8-api-документация) | На каждой из шести страниц Swagger UI загружается список операций |
| `docker compose logs --tail=100` | Нет повторяющихся ошибок запуска сервисов |

Статус `Up` означает, что процесс контейнера работает. Готовность интерфейса и документации оценивайте отдельно. Учебные данные для входа указаны в разделе [Login исходного проекта][login].


## 7. Адреса сервисов

Адреса `localhost` работают на компьютере с запущенным стендом. В столбце портов слева указан порт Windows, справа — порт внутри контейнера.

| Сервис | Хост → контейнер | Прямой адрес | Через Assets |
|---|---|---|---|
| Assets | `80 → 3003` | [Сайт](http://localhost/) и [панель администратора](http://localhost/admin) | Точка входа |
| Booking | `3000 → 3000` | <http://localhost:3000/booking/> | <http://localhost/api/booking/> |
| Room | `3001 → 3001` | <http://localhost:3001/room/> | <http://localhost/api/room/> |
| Branding | `3002 → 3002` | <http://localhost:3002/branding/> | <http://localhost/api/branding/> |
| Auth | `3004 → 3004` | <http://localhost:3004/auth/> | <http://localhost/api/auth/> |
| Report | `3005 → 3005` | <http://localhost:3005/report/> | <http://localhost/api/report/> |
| Message | `3006 → 3006` | <http://localhost:3006/message/> | <http://localhost/api/message/> |

Прямой адрес служит префиксом для операций API.

## 8. API-документация

Для работы с документацией используйте ссылки в столбце Swagger UI. В последнем столбце приведены пути к описанию API в формате JSON для инструментов, которые поддерживают импорт OpenAPI.

| Сервис | Swagger UI | Спецификация OpenAPI |
|---|---|---|
| Booking | [Открыть Swagger](http://localhost/api/booking/swagger-ui/index.html) | [JSON](http://localhost/api/booking/v3/api-docs) |
| Room | [Открыть Swagger](http://localhost/api/room/swagger-ui/index.html) | [JSON](http://localhost/api/room/v3/api-docs) |
| Branding | [Открыть Swagger](http://localhost/api/branding/swagger-ui/index.html) | [JSON](http://localhost/api/branding/v3/api-docs) |
| Auth | [Открыть Swagger](http://localhost/api/auth/swagger-ui/index.html) | [JSON](http://localhost/api/auth/v3/api-docs) |
| Report | [Открыть Swagger](http://localhost/api/report/swagger-ui/index.html) | [JSON](http://localhost/api/report/v3/api-docs) |
| Message | [Открыть Swagger](http://localhost/api/message/swagger-ui/index.html) | [JSON](http://localhost/api/message/v3/api-docs) |

## 9. Управление окружением

Откройте PowerShell в каталоге исходного приложения.

```powershell
cd Путь_до_папки\restful-booker-platform
```

| Задача | Команда | Что произойдёт |
|---|---|---|
| Запустить уже собранный стенд | `docker compose up -d` | Compose создаст недостающие контейнеры и запустит сервисы |
| Посмотреть состояния | `docker compose ps -a` | В вывод попадут и остановленные контейнеры |
| Получить последние записи | `docker compose logs --tail=100` | По каждому сервису отобразится до 100 последних строк |
| Следить за Booking | `docker compose logs -f --tail=50 rbp-booking` | После последних 50 строк выводятся новые. `Ctrl+C` завершит просмотр |
| Остановить с сохранением контейнеров | `docker compose stop` | Процессы завершатся |
| Запустить после `stop` | `docker compose start` | Запустятся существующие контейнеры |
| Перезапустить один сервис | `docker compose restart rbp-booking` | Перезапустится процесс Booking |
| Перезапустить весь стенд | `docker compose restart` | Перезапустятся все сервисы |
| Удалить контейнеры стенда | `docker compose down` | Compose остановит и удалит контейнеры и созданную сеть проекта |

> **Перед остановкой сохраните нужные данные и логи.** Даже при сохранении контейнера процесс Java завершится. Для Booking это означает потерю изменений в оперативной памяти.

После изменения Java-кода повторите [сборку Maven и Docker](#6-развёртывание). Обычный `restart` запускает существующий контейнер со старым приложением.

## 10. Данные и ограничения

### Хранение данных Booking

[Класс BookingDB][bookingdb] создаёт базу H2 в памяти процесса с адресом `jdbc:h2:mem:rbp-booking;MODE=MySQL`. При инициализации выполняются [создание схемы][schema] и [загрузка начальных записей][seed]. Режим совместимости с MySQL задаёт поведение H2. Отдельный сервер MySQL для этой конфигурации не требуется.

| Событие | Ожидаемое влияние на Booking по исходному коду |
|---|---|
| Обновление страницы в браузере | Жизненный цикл процесса Booking продолжается |
| Перезапуск `rbp-booking` или `stop` и затем `start` | Новый процесс создаёт базу заново и загружает начальные записи |
| `down` и затем `up -d` | Новый контейнер запускает процесс с новой базой |
| Срабатывание предусмотренного сброса | Код Booking очищает брони и повторно загружает начальные данные |

Эти выводы относятся к реализации Booking. Хранение данных остальных сервисов следует устанавливать по их собственной конфигурации. Отдельный эксперимент со сбросом данных не проводился.

### Плановый сброс и особенности стенда

В документации [Booking][booking] и [Room][room] описан параметр `dbRefresh`. Положительное целое число задаёт интервал сброса в минутах. Пустое значение или `0` отключает периодический сброс по этому параметру. Это отдельный механизм, который действует во время работы приложения.

В [файле Compose][compose] интервал явно не задан. Чтобы посмотреть, задана ли переменная в работающих контейнерах, выполните следующие команды.

```powershell
docker compose exec rbp-booking printenv dbRefresh
docker compose exec rbp-room printenv dbRefresh
```

Если `printenv` не вывел значение, переменная в окружении контейнера отсутствует. Фактический интервал на исходном стенде не измерялся. Настройки общедоступного [демонстрационного сайта](https://automationintesting.online/) могут отличаться от локальных.

Для повторяемой работы сохраняйте исходные данные отдельно от контейнеров. Используйте вымышленные контакты. Перед публикацией логов удаляйте токены, cookies и личные сведения. На исходном стенде Docker публиковал порты на `0.0.0.0` и `[::]`, поэтому доступность с других устройств зависит от сетевых правил компьютера.

## 11. Диагностика

Сначала определите, на каком этапе возникла проблема. До создания контейнеров основной источник информации — вывод Maven или сборки Docker. После запуска используйте `docker compose ps -a` и логи нужного сервиса.

### 11.1. Docker CLI не подключается к движку

**Симптом.** Сборка прерывается до создания образов.

```text
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
The system cannot find the file specified.
```

**Причина.** В момент обращения клиент не мог подключиться к каналу Linux-движка Docker Desktop. По одному сообщению нельзя установить, был ли Docker Desktop закрыт или ещё запускался.

**Решение.** Запустите Docker Desktop, дождитесь готовности Linux-движка и выполните `docker context ls`, затем `docker info`. На описанном стенде использовался контекст `desktop-linux`.

**Признак восстановления.** В выводе `docker info` присутствуют `Server Version` и `OSType: linux`. Пустой список `docker compose ps` до первого запуска проекта допустим.

### 11.2. Терминал не находит Maven

**Симптом.** При запросе версии Maven Windows сообщает об ошибке.

```text
'mvn' is not recognized as an internal or external command
```

**Причина.** Текущий терминал не находит исполняемый файл Maven. Возможны отсутствие установки, неверный `Path` или открытое до изменения переменных окно терминала.

**Решение.** Установите Maven при необходимости. Добавьте его каталог `bin` в `Path`, проверьте `JAVA_HOME` и откройте новое окно PowerShell.

```powershell
Get-Command mvn
$env:JAVA_HOME
mvn -version
```

**Признак восстановления.** PowerShell находит `mvn.cmd`, а Maven показывает собственную версию и ожидаемый JDK.

### 11.3. Docker не находит каталог target

**Симптом.** На этапе `COPY` сборка образов серверных сервисов завершается ошибкой. Пример для Booking приведён ниже.

```text
COPY target/restful-booker-platform-booking-*-exec.jar ./booking.jar
ERROR: lstat /target: no such file or directory
```

**Причина.** [Dockerfile Booking][dockerfile] копирует готовый исполняемый JAR-файл. На исходном стенде при первой попытке Docker не нашёл каталог с артефактами сборки.

**Решение.** Из корня приложения выполните `mvn clean install -DskipTests`. После `BUILD SUCCESS` проверьте наличие шести JAR-файлов по пункту 6.3 и повторите `docker compose up -d --build`. Если файлы есть, проверьте выбранный каталог проекта и правила исключения из контекста сборки.

**Признак восстановления.** Этап `COPY` проходит успешно, а после запуска `docker compose ps -a` показывает все семь сервисов. Если контейнеры ещё не созданы, пустой вывод `docker compose logs` ожидаем.

### 11.4. Swagger UI сообщает об ошибке конфигурации

**Симптом.** При открытии `http://localhost:3000/booking/swagger-ui/index.html` видна оболочка Swagger и сообщение `Failed to load remote configuration`. Во вкладке Network зафиксирован следующий запрос.

```text
GET http://localhost:3000/api/booking/v3/api-docs/swagger-config
404 Not Found
```

**Причина.** Контейнер Booking запускается с профилем `prod`. В [конфигурации профиля][prod] путь к настройкам начинается с `/api/booking/`. На порту `3000` браузер отправляет этот запрос непосредственно сервису. Маршрут `/api/...` обслуживает Assets, опубликованный на порту `80`.

**Решение.** Откройте [Swagger Booking через Assets](http://localhost/api/booking/swagger-ui/index.html). Для других сервисов используйте [таблицу Swagger UI](#8-api-документация).

**Признак восстановления.** Страница показывает список операций Booking. Если вместо страницы отображается JSON с `bookings`, проверьте окончание URL. Для Swagger UI требуется `/swagger-ui/index.html`.

## Источники

Конфигурация рабочей станции и сведения о доступности интерфейсов зафиксированы при подготовке QA-001.

- **Проект и сборка** — [README][readme], [корневой POM][pom], [Compose][compose], [Dockerfile Booking][dockerfile].
- **Маршрутизация** — [Assets][assets], [обработчик Booking][handler], [профиль prod][prod].
- **Данные** — [BookingDB][bookingdb], [схема][schema], [начальные записи][seed], [Booking][booking], [Room][room].
- **Инструменты** — [Git switch](https://git-scm.com/docs/git-switch), [Maven Surefire](https://maven.apache.org/surefire/maven-surefire-plugin/examples/skipping-tests.html), [Compose up](https://docs.docker.com/reference/cli/docker/compose/up/), [stop](https://docs.docker.com/reference/cli/docker/compose/stop/), [restart](https://docs.docker.com/reference/cli/docker/compose/restart/), [down](https://docs.docker.com/reference/cli/docker/compose/down/).

[readme]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/README.md
[login]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/README.md#login
[pom]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/pom.xml
[compose]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/docker-compose.yml
[dockerfile]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/booking/Dockerfile
[assets]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/assets/README.md
[handler]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/assets/src/app/ui-api/booking/route.ts
[prod]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/booking/src/main/resources/application-prod.properties
[bookingdb]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/booking/src/main/java/com/automationintesting/db/BookingDB.java
[schema]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/booking/src/main/resources/db.sql
[seed]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/booking/src/main/resources/seed.sql
[booking]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/booking/README.md
[room]: https://github.com/mwinteringham/restful-booker-platform/blob/2069ba1c622c7327395d329eccdbe4e8ea90349f/room/README.md
