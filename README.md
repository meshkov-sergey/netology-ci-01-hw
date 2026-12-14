# Домашнее задание к занятию 11 «Teamcity» — Мешков Сергей

---

## 1. Описание проекта

В рамках выполнения задания была развёрнута CI/CD-инфраструктура на базе **TeamCity** в Yandex Cloud, настроена сборка Maven-проекта `example-teamcity` с деплоем артефактов в **Nexus Repository**, а также реализована ветвевая логика сборки и миграция конфигурации в Git-репозиторий.

---

## 2. Архитектура и структура проекта

```text
netology-ci-01-hw/
├── example-teamcity/          # Форк репозитория example-teamcity
│   ├── pom.xml                # Обновлён URL Nexus
│   ├── settings.xml           # Креды Nexus (загружен в TeamCity)
│   ├── src/
│   │   ├── main/java/plaindoll/
│   │   │   ├── HelloPlayer.java
│   │   │   └── Welcomer.java  # Добавлен метод sayHunterReply()
│   │   └── test/java/plaindoll/
│   │       └── WelcomerTest.java  # Добавлен тест на hunter
│   └── .teamcity/             # Kotlin DSL конфигурации (Versioned Settings)
└── img/                       # Скриншоты этапов
```

---

## 3. Инфраструктура в Yandex Cloud

Все ресурсы созданы через `yc` CLI в зонах `ru-central1-a`, `ru-central1-d`, `ru-central1-e`.

### 3.1. TeamCity Server
- **VM**: `teamcity-server`, 2 vCPU / 4 GB RAM / 20 GB HDD, `ru-central1-a`
- **Публичный IP**: `89.169.129.32`
- **Образ**: Container Optimized Image + `jetbrains/teamcity-server`
- **Порт**: `8111`

### 3.2. TeamCity Agent
- **VM**: `teamcity-agent`, 2 vCPU / 4 GB RAM / 20 GB HDD, `ru-central1-d`
- **Публичный IP**: `153.51.168.66`
- **Образ**: `jetbrains/teamcity-agent`
- **Переменная окружения**: `SERVER_URL=http://89.169.129.32:8111`
- **Агент авторизован** в TeamCity (статус `Connected`)

### 3.3. Nexus Repository
- **VM**: `nexus`, 2 vCPU / 4 GB RAM / 20 GB HDD, `ru-central1-e`
- **Публичный IP**: `153.51.117.13`
- **Образ**: `sonatype/nexus3`
- **Порт**: `8081`
- **Создан hosted-репозиторий**: `maven-releases-hw`

---

## 4. Настройка сборки в TeamCity

### 4.1. Проект и VCS
- Создан **fork** репозитория `aragastmatb/example-teamcity` → `meshkov-sergey/example-teamcity`.

![Fork репозитория](img/04-github-fork.png)

- В TeamCity создан проект `Netology_CI` из URL форка (Any Git URL, Anonymous).

![Анонимное подключение к репозиторию](img/05-teamcity-anonymous.png)

- Выполнен **autodetect** конфигурации: Maven-шаг с `clean test`.

![Autodetect конфигурации](img/07-teamcity-autodetect.png)

### 4.2. Первоначальная настройка TeamCity
- Выбор встроенной БД (Internal database).

![Выбор базы данных](img/02-teamcity-db-select.png)

- Стартовая страница TeamCity.

![Стартовая страница TeamCity](img/03-teamcity-welcome.png)

### 4.3. Условия сборки по веткам
Настроены два шага Maven с parameter-based execution conditions:

| Шаг | Goals | Условие выполнения |
|---|---|---|
| `deploy` | `clean deploy` | `teamcity.build.branch.is_default equals true` (только `master`) |
| `test` | `clean test` | `teamcity.build.branch does-not-equal master` (все кроме `master`) |

![Итоговые шаги сборки](img/12-teamcity-build-steps-final.png)

### 4.4. Maven Settings и pom.xml
- Создан `settings.xml` с кредами Nexus (`id=nexus-releases`), загружен в TeamCity (Project Settings → Maven Settings).
- В `pom.xml` обновлён `<distributionManagement>`:
  - `id`: `nexus` → `nexus-releases`
  - `url`: `http://153.51.117.13:8081/repository/maven-releases-hw/`

### 4.5. Первая сборка master
- Сборка `#2` по ветке `master` прошла успешно: `Tests passed: 5`, шаг `deploy` выполнен.

![Успешная сборка master](img/11-teamcity-build-success.png)

- Артефакт `plaindoll-0.0.2.jar` появился в Nexus (`maven-releases-hw`).

![Артефакт в Nexus](img/15-nexus-artifact.png)

---

## 5. Nexus Repository

- Установка и первичная настройка Nexus.

![Вход в Nexus](img/13-nexus-login.png)

- Настройка публичного адреса Nexus.

![Публичный адрес Nexus](img/13-nexus-public-address.png)

- Создание hosted-репозитория `maven-releases-hw`.

![Создание репозитория в Nexus](img/13-nexus-create-repo-unique.png)

---

## 6. Ветка feature/add_reply

### 6.1. Изменения в коде
- В `Welcomer.java` добавлен метод:
  ```java
  public String sayHunterReply() {
      return "The hunter must hunt, even in the waking world.";
  }
  ```
- В `WelcomerTest.java` добавлен тест:
  ```java
  @Test
  public void welcomerSaysHunterReply() {
      assertThat(welcomer.sayHunterReply(), containsString("hunter"));
  }
  ```

### 6.2. Push и сборка
- Создана ветка `feature/add_reply`, изменения закоммичены и запушены.
- Сборка по ветке `feature/add_reply` должна была запуститься автоматически (шаг `test`), так как ветка не `master`.

### 6.3. Merge в master
- Выполнен merge `feature/add_reply` → `master` локально и push.
- Сборка `master` запущена, шаг `deploy` выполнен.

---

## 7. Миграция конфигурации в репозиторий

- Включены **Versioned Settings** (Project Settings → Versioned Settings → Synchronization enabled).
- Формат: **Kotlin DSL**, VCS Root — `meshkov-sergey/example-teamcity`, ветка `master`.
- TeamCity закоммитил в репозиторий папку `.teamcity/` с файлами:
  - `settings.kts`
  - `pom.xml`
  - `pluginData/_Self/mavenSettings` (settings.xml)

![Versioned Settings](img/16-teamcity-versioned-settings.png)

![Синхронизация Versioned Settings](img/16-teamcity-versioned-sync.png)

![Конфигурация в репозитории](img/17-teamcity-versioned-settings.png)

---

## 8. Проблемы и решения (Troubleshooting)

1. **Квота HDD в зоне `ru-central1-a` (20 GB)** — при создании VM с диском 30 GB возникла ошибка `ResourceExhausted`.
   - *Решение:* уменьшен размер диска до 20 GB; агент и Nexus размещены в других зонах (`ru-central1-d`, `ru-central1-e`), где HDD-квота свободна.

2. **Минимальный размер диска COI — 15 GB** — попытка создать VM с 10 GB дала ошибку `Disk size must be greater or equal than 15.0 GB`.
   - *Решение:* использован диск 20 GB (максимум квоты в `ru-central1-a`).

3. **Контейнер TeamCity в статусе `Created`** — при создании через `yc create-with-container` с `--container-command docker-entrypoint.sh` контейнер не запускался (`executable file not found in $PATH`).
   - *Решение:* удалён неработающий контейнер, запущен вручную через `docker run` без указания entrypoint.

4. **Контейнер завершался с `Exited (1)`** — образ TeamCity запускается от UID 1000, а смонтированные каталоги принадлежали root.
   - *Решение:* `sudo chown -R 1000:1000 /opt/teamcity/data /opt/teamcity/logs`.

5. **SSH `Connection refused`** — после создания VM sshd не принимал соединения, хотя в serial-консоли был `Started OpenBSD Secure Shell server`.
   - *Решение:* пересоздана VM с диском 20 GB; проблема была связана с нехваткой места под распаковку образа.

6. **Versioned Settings: `Anonymous authentication has failed`** — TeamCity не мог закоммитить `.teamcity/` в репозиторий, так как VCS Root использовал Anonymous.
   - *Решение:* создан GitHub Personal Access Token (classic) со scope `repo`, VCS Root переключён на Password/Token.

7. **Versioned Settings: `the generator job did not produce .teamcity/generated_settings.zip artifact`** — generator job (DSL execution step) падал с `TeamCity is unable to read Maven project`.
   - *Статус:* синхронизация настроек в репозиторий выполнена (`.teamcity/` закоммичен), но применение DSL из VCS обратно на сервер требует дополнительной отладки Maven-зависимостей агента. На выполнение основной части задания это не влияет.

---

## 9. Проверка и результат

- Сборка `master` (`#2`) — **Success**, `Tests passed: 5`, шаг `deploy` выполнен.
- Артефакт `plaindoll-0.0.2.jar` присутствует в Nexus (`maven-releases-hw/org/netology/plaindoll/0.0.2`).
- Ветка `feature/add_reply` создана, метод и тест добавлены, push выполнен, merge в `master` выполнен.
- Конфигурация TeamCity мигрирована в репозиторий (`.teamcity/settings.kts`, `pom.xml`).

---

## 10. Флаги и команды, использованные в работе

- `yc compute instance create-with-container` — создание VM с автоматическим запуском Docker-контейнера.
- `--container-env SERVER_URL=...` — передача переменной окружения агенту.
- `--create-boot-disk size=20,type=network-hdd` — размер и тип загрузочного диска.
- `--network-interface subnet-name=...,nat-ip-version=ipv4` — привязка к подсети и публичный IPv4.
- `docker run -d --name ... -p 8111:8111 -v ...` — ручной запуск контейнера TeamCity.
- `git checkout -b feature/add_reply` — создание ветки.
- `git merge feature/add_reply` — merge в master.

---

## Автор
- **Студент**: Мешков Сергей
- **Курс**: Netology, DevOps
