<div align="center">

# Привет, я Таня 👋
### Java Backend Developer (Junior / Intern)

Студентка ИТММ ННГУ (Computer Science) и выпускница трека Java-разработки в **Т-Академии**. Проектирую отказоустойчивые бэкенд-сервисы на **Java / Spring Boot**, работаю с реляционными базами данных (**PostgreSQL**), брокерами сообщений (**Kafka**) и многопоточностью.

[![Telegram](https://img.shields.io/badge/Telegram-@netblinhorek-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/netblinhorek)
[![VK](https://img.shields.io/badge/VK-kushinadattebaneee-0077FF?style=for-the-badge&logo=vk&logoColor=white)](https://vk.ru/kushinadattebaneee)
[![HH.ru](https://img.shields.io/badge/Резюме-hh.ru-D6001C?style=for-the-badge)](https://nn.hh.ru/resume/18840f43ff1043db270039ed1f624d73763257)

</div>

---

### 🛠 Технологический стек

* **Языки:** Java 21/25, SQL, Python, C/C++
* **Backend & Frameworks:** Spring Boot, Spring Data JPA, Spring Security, REST API, Picocli, Jackson
* **Базы данных и кэширование:** PostgreSQL, MySQL, Flyway, Redis
* **Брокеры сообщений и интеграции:** Apache Kafka, Apache POI
* **Тестирование и качество кода:** JUnit 5, Mockito, Testcontainers, Checkstyle, Spotless, Error Prone, NullAway
* **Инфраструктура и инструменты:** Docker, Docker Compose, Git (GitHub / GitLab), Linux

---

### 🚀 Ключевые проекты

| Проект | Описание | Стек |
| :--- | :--- | :--- |
| **[Subscription & Creator Platform](#)** *(в разработке)* | Микросервисы **Billing** и **Analytics** для платформы монетизации контента (аналог Boosty): управление подписками, оркестрация платежей, счётчики в Redis, события через Kafka и экспорт отчётов в Excel. | `Java` `Spring Boot` `PostgreSQL` `Kafka` `Redis` `Apache POI` |
| **[Incident Radar](https://github.com/netblinhorek/incident-radar)** | Потоковый CLI-анализатор логов **NGINX** (локальные файлы, glob-шаблоны, URL) с фильтрацией по датам, расчётом 95-го перцентиля размера ответа и генерацией отчётов в JSON и Markdown. | `Java 25` `Picocli` `Jackson` `Gradle` `JUnit 5` |
| **[Deal Radar](#)** | Многопоточная CLI-утилита для мониторинга цен: параллельный опрос HTTP API партнёров, нормализация валют в минорных единицах (`Money`) и уведомления при достижении целевой цены. | `Java 25` `Concurrency` `HTTP Client` `JUnit 5` |
| **[Banking Core DB](https://github.com/netblinhorek)** | Проектирование реляционной БД банковского ядра: нормализованная схема счетов, транзакций и клиентов, триггеры, хранимые процедуры, составные/частичные индексы и оптимизация запросов. | `PostgreSQL` `PL/pgSQL` `SQL` `ER-моделирование` |
| **[Cashback Merge](https://github.com/netblinhorek/cashback-merge-java)** | Консольная головоломка в стиле 2048 с загрузкой правил и вероятностей генерации плиток из JSON (`BigDecimal` валидация) и детерминированным режимом по `seed`. | `Java 25` `Jackson` `JUnit 5` `Checkstyle` |
| **[Wordle CLI](https://github.com/netblinhorek/wordle-cli-java)** | Консольная игра «5 букв» с двухпроходным алгоритмом проверки повторяющихся букв, воспроизводимыми партиями по `seed` и модульной архитектурой. | `Java 25` `Gradle` `JUnit 5` `NullAway` |

---

### 🎯 Инженерные принципы, которых придерживаюсь
* **Чистая архитектура:** разделение доменной логики, валидации, конфигурации и слоя представления.
* **Точность данных:** использование целочисленных минорных единиц для денежных расчётов и `BigDecimal` для вероятностей вместо типов с плавающей точкой.
* **Надёжность:** покрытие бизнес-логики юнит- и интеграционными тестами, соблюдение правил статического анализа.

---

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=netblinhorek&show_icons=true&theme=tokyonight&hide_border=true)
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=netblinhorek&layout=compact&theme=tokyonight&hide_border=true)

</div>
