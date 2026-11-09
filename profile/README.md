<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TungoAI/.github/main/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TungoAI/.github/main/assets/hero-light.svg">
  <img alt="Tungo AI — ИИ-платформа автоматизации бухгалтерии и 1С" src="https://raw.githubusercontent.com/TungoAI/.github/main/assets/hero-dark.svg" width="100%">
</picture>

<br/>

[![Tungo Platform API](https://img.shields.io/badge/API-api.tungo.kz-10344C?style=for-the-badge&labelColor=0C6FA6)](https://api.tungo.kz)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0%20(82%20метода)-0C6FA6?style=for-the-badge&labelColor=10344C)](https://api.tungo.kz/openapi/platform.json)
[![Webhooks](https://img.shields.io/badge/Webhooks-22%20события%20Svix-E3A417?style=for-the-badge&labelColor=10344C)](https://github.com/TungoAI)
[![1C:Enterprise](https://img.shields.io/badge/1С:Предприятие-8.3%20%7C%20БП%20РК%203.0-10344C?style=for-the-badge&labelColor=E3A417)](https://tungo.kz)

**[**🌐 Платформа tungo.kz**](https://tungo.kz)** · **[**📖 Спецификация OpenAPI 3.1**](https://api.tungo.kz/openapi/platform.json)** · **[**📦 10 официальных SDK**](#-официальные-sdk-10-языков)** · **[**⚡ Быстрый старт**](#-быстрый-старт-в-3-строки)** · **[**🎨 Брендбук и логотипы**](#-фирменный-стиль-и-логотипы)**

</div>

---

## О платформе Tungo AI

<img align="right" width="116" src="https://raw.githubusercontent.com/TungoAI/.github/main/assets/logo06.svg" alt="Эмблема Tungo AI" />

> **Знак Tungo AI** — розетка из четырёх одинаковых спиралей. Спираль — мотив казахского орнамента; четыре элемента вращаются вокруг единого центра: данные из **1С:Предприятие**, **банковских выписок**, **ИС ЭСФ** и **первичных документов** собираются в единую интеллектуальную систему.

**Tungo AI** — платформа ИИ-бухгалтерии и финансовой автоматизации для бизнеса и бухгалтерских компаний Казахстана:

- **🤖 ИИ-бухгалтер (`Chat` & `SSE Streaming`)** — отвечает на финансовые и налоговые вопросы по живой базе 1С, рассчитывает НДС/КПН, формирует проводки и поддерживает потоковую генерацию (`text/event-stream`) с прозрачной тарификацией каждого хода в тиынах (`cost_tiyn`).
- **📄 Потоковое распознавание первички и выписок (`Batches` & `Proposals`)** — пакетная обработка сканов/PDF накладных, АВР, ЭСФ и банковских выписок `1CClientBankExchange` (`.txt`) с проверкой 12-значных БИН/ИИН РК по модулю 11 и подготовкой готовых предложений (`Proposal`) к проведению в 1С.
- **⚙️ Сценарии автоматизации (`Automations`)** — запуск регламентных цепочек, триггеры по расписанию и приём внешних событий из CRM / ERP / банков через защищённые входящие хуки `/hooks/{token}` (`HMAC-SHA256`).
- **🔗 Прямой коннектор к 1С (`Connector` & `OneC`)** — чтение оборотно-сальдовой ведомости (ОСВ), справочников контрагентов, договоров, номенклатуры, банковских счетов и безопасная запись документов в 1С.
- **🔔 Надёжные вебхуки (`Svix / Standard Webhooks`)** — 22 типа исходящих событий в реальном времени (`proposal.written`, `batch.completed`, `automation.run.completed`, `connector.online` и др.) с криптографической верификацией `whsec_…`.

---

## 📦 Официальные SDK (10 языков)

Все официальные SDK автоматически генерируются из единого контракта `openapi.platform.json` с помощью нашего генератора **Tungo SDKgen** и проходят единый кросс-языковой набор conformance-тестов (вектора криптографии Svix и HMAC-SHA256, форматирование тиынов `₸`, валидация БИН/ИИН РК, разбор потоков SSE, ретраи с `Retry-After` и курсорная авто-пагинация).

| Язык | Репозиторий | Пакет / Модуль | Установка | Особенности |
| :--- | :--- | :--- | :--- | :--- |
| **TypeScript / Node.js** | [`TungoAI/tungo-sdk-typescript`](https://github.com/TungoAI/tungo-sdk-typescript) | `@tungo/sdk` | `npm install @tungo/sdk` | Node 18+ / Bun / Deno / Edge, `0` зависимостей, `AsyncGenerator` SSE, `listAll()` |
| **Python** | [`TungoAI/tungo-sdk-python`](https://github.com/TungoAI/tungo-sdk-python) | `tungo-sdk` | `pip install tungo-sdk` | Python 3.10+, синхронный `TungoClient` и асинхронный `AsyncTungoClient` |
| **Go** | [`TungoAI/tungo-sdk-go`](https://github.com/TungoAI/tungo-sdk-go) | `github.com/TungoAI/tungo-sdk-go` | `go get github.com/TungoAI/tungo-sdk-go` | Go 1.23+, итераторы `iter.Seq2`, `context.Context`, `0` внешних зависимостей |
| **Rust** | [`TungoAI/tungo-sdk-rust`](https://github.com/TungoAI/tungo-sdk-rust) | `tungo-sdk` | `cargo add tungo-sdk` | Rust 1.75+, `TungoClient::builder()`, строгие типы, `0` внешних крейтов |
| **PHP** | [`TungoAI/tungo-sdk-php`](https://github.com/TungoAI/tungo-sdk-php) | `tungo/sdk` | `composer require tungo/sdk` | PHP 8.2+, генераторы `Generator` для `listAll()`, `TungoMoney`, `TungoWebhooks` |
| **Java** | [`TungoAI/tungo-sdk-java`](https://github.com/TungoAI/tungo-sdk-java) | `kz.tungo:tungo-sdk` | Maven / Gradle (`kz.tungo:tungo-sdk:0.1.0`) | Java 17+, `java.net.http.HttpClient`, встроенные ретраи и верификация Svix |
| **Kotlin** | [`TungoAI/tungo-sdk-kotlin`](https://github.com/TungoAI/tungo-sdk-kotlin) | `kz.tungo:tungo-sdk-kotlin` | Gradle (`kz.tungo:tungo-sdk-kotlin:0.1.0`) | Kotlin 2.0+, идиоматичный DSL, `Sequence` авто-пагинация, `SSEEvent` |
| **Swift** | [`TungoAI/tungo-sdk-swift`](https://github.com/TungoAI/tungo-sdk-swift) | `TungoSDK` | Swift Package Manager (`TungoAI/tungo-sdk-swift`) | Swift 5.10+ (`macOS 13+` / `iOS 16+`), `async/await`, `Sendable`, `URLSession` |
| **Ruby** | [`TungoAI/tungo-sdk-ruby`](https://github.com/TungoAI/tungo-sdk-ruby) | `tungo-sdk` | `gem install tungo-sdk` | Ruby 3.2+, ленивый `Enumerator` для `_all`, `Tungo::Money`, `Tungo::Webhooks` |
| **C# / .NET** | [`TungoAI/tungo-sdk-dotnet`](https://github.com/TungoAI/tungo-sdk-dotnet) | `Tungo.Sdk` | `dotnet add package Tungo.Sdk` | .NET 8+, `IAsyncEnumerable<T>`, `CancellationToken`, `TungoMoney` |

---

## ⚡ Быстрый старт в 3 строки

Мы спроектировали SDK так, чтобы **новичок** мог решить задачу в одну строчку (`ask()`, `uploadBankStatement()`, `runScenarioAndWait()`), а **инженер-архитектор** имел полный контроль над таймаутами, идемпотентностью (`Idempotency-Key`), сырыми заголовками (`requestRaw()`) и телеметрией (`onRequest` / `onResponse`).

### TypeScript (`@tungo/sdk`)

```ts
import { TungoClient, TungoMoney, TungoKazakhstan } from '@tungo/sdk';

const tungo = new TungoClient({
  apiKey: process.env.TUNGO_API_KEY,       // tg_live_...
  companyId: process.env.TUNGO_COMPANY_ID, // co_... (подставляется автоматически)
});

// 1. Спросить ИИ-бухгалтера в одну строку
const turn = await tungo.ask('co_01h455vb4pex5vsknk084sn02q', 'Какой НДС к уплате за 3 квартал?');
console.log(turn.answer);
console.log('Стоимость хода:', TungoMoney.formatTiyn(turn.usage?.cost_tiyn ?? 0)); // напр. "1,85 ₸"

// 2. Потоковый ответ (SSE) со сборкой итогового текста в реальном времени
const streamed = await tungo.streamChatWithResult(
  'co_01h455vb4pex5vsknk084sn02q',
  'Проверь корректность БИН контрагентов в последних счетах',
  (delta) => process.stdout.write(delta),
);

// 3. Валидация 12-значного БИН/ИИН РК (двухпроходный алгоритм по модулю 11)
console.log(TungoKazakhstan.isValidBinIin('990140000017')); // true
```

### Python (`tungo-sdk`)

```python
from tungo_sdk import TungoClient, AsyncTungoClient, TungoMoney, TungoKazakhstan

# Синхронный или асинхронный клиент (контекстный менеджер)
with TungoClient(api_key="tg_live_...", company_id="co_...") as client:
    turn = client.ask(prompt="Покажи топ-5 дебиторов по 1С")
    print(turn["answer"])

    # Автоматическая курсорная пагинация по всем предложениям (Proposals)
    for proposal in client.proposals.list_all():
        print(proposal["id"], TungoMoney.format_tiyn(proposal.get("amount_tiyn", 0)))
```

### Go (`github.com/TungoAI/tungo-sdk-go`)

```go
package main

import (
	"context"
	"fmt"

	tungo "github.com/TungoAI/tungo-sdk-go"
)

func main() {
	ctx := context.Background()
	client := tungo.NewClient(
		tungo.WithAPIKey("tg_live_..."),
		tungo.WithCompanyID("co_..."),
	)

	ans, _ := client.Ask(ctx, tungo.AskInput{Prompt: "Сверь остатки по Kaspi Pay за ноябрь"})
	fmt.Println(ans.Reply)
	fmt.Println(tungo.FormatTiyn(tungo.ToTiyn(45000.50), "KZT")) // 45 000,50 ₸
}
```

### Rust (`tungo-sdk`)

```rust
use tungo_sdk::{AskInput, TungoClient, TungoMoney};

fn main() -> Result<(), tungo_sdk::TungoError> {
    let client = TungoClient::builder()
        .api_key("tg_live_...")
        .company_id("co_...")
        .build();

    let out = client.ask(AskInput::new("Подготовь платёжные поручения на подпись"))?;
    println!("Ответ: {} (диалог {})", out.reply, out.dialog_id);
    println!("Сумма: {}", TungoMoney::format_tiyn(4_500_050, "KZT")); // 45 000,50 ₸
    Ok(())
}
```

---

## 🏛 Архитектура публичного API (`https://api.tungo.kz`)

```mermaid
flowchart LR
    subgraph Sources["Источники данных и интеграции"]
        Bank["Банковские выписки\n1CClientBankExchange"]
        Docs["Первичка (PDF / Сканы)\nНакладные · АВР · ЭСФ"]
        CRM["CRM / ERP / Биллинг\nSDK (10 языков)"]
    end

    subgraph Tungo["Платформа Tungo AI (api.tungo.kz)"]
        API["Public REST & SSE API\n82 метода · OpenAPI 3.1"]
        AI["ИИ-бухгалтер и OCR-пайплайн\nChat · Batches · Proposals"]
        Auto["Сценарии автоматизации\nAutomations & /hooks/{token}"]
    end

    subgraph OneC["1С:Предприятие 8.3 (Казахстан)"]
        Conn["Tungo 1C Connector\nОСВ · Справочники · Запись в 1С"]
    end

    subgraph Events["Событийная шина"]
        Svix["Вебхуки Svix (whsec_...)\n22 типа событий"]
    end

    Bank --> API
    Docs --> API
    CRM --> API
    API --> AI
    API --> Auto
    AI <--> Conn
    Auto --> Conn
    AI --> Svix
    Auto --> Svix
```

### Справочник всех 13 ресурсов API

| Ресурс | Назначение | Ключевые операции |
| :--- | :--- | :--- |
| **`apiKeys`** | Управление API-ключами | Просмотр текущего ключа (`GET /v1/api-key`), выпуск и отзыв ключей воркспейса |
| **`workspaces`** | Рабочие пространства | Получение профиля, участников и настроек воркспейса |
| **`companies`** | Организации (ЮЛ / ИП РК) | Создание и настройка компаний, БИН/ИИН, налоговых режимов и учётной политики |
| **`connector`** | Коннектор к 1С:Предприятие | Привязка информационной базы 1С, проверка статуса онлайн, принудительная синхронизация |
| **`onec`** | Живые данные 1С | Запрос ОСВ (`osv`), карточки счёта, контрагентов, договоров, номенклатуры, банковских счетов и проведение документов |
| **`batches`** | Пакеты распознавания | Загрузка пачек документов, банковских выписок (`createBankStatement`), опрос прогресса и перезапуск |
| **`proposals`** | Предложения к записи в 1С | Список, фильтрация, правка реквизитов, сопоставление с 1С и запись документа в базу 1С (`writeTo1c`) |
| **`automations`** | Сценарии автоматизации | Управление сценариями, запуск (`runScenario`), история запусков (`runs`) и входящие хуки `/hooks/{token}` |
| **`chat`** | ИИ-бухгалтер (Диалоги) | Синхронный и потоковый (`SSE`) чат с ИИ-бухгалтером, ответы на уточняющие вопросы (`answer`), история сообщений |
| **`files`** | Файловое хранилище | Загрузка первичных файлов, получение метаданных и скачивание оригиналов |
| **`events`** | Журнал событий | Аудит-лог доменных событий компании с курсорной пагинацией |
| **`webhooks`** | Исходящие вебхуки (Svix) | Управление подписками на 22 типа событий, ротация секретов `whsec_…`, история доставок |
| **`platform`** | Биллинг и баланс платформы | Баланс в тиынах, детализация потребления (`usage`), счета (`invoices`) и пополнение |

---

## 🎨 Фирменный стиль и логотипы

Все официальные векторные логотипы и гайдлайны дизайн-системы **Tungo AI** доступны в директории [`assets/`](./assets):

| Цвет | Название | HEX | Применение |
| :--- | :--- | :--- | :--- |
| 🟦 **Navy** | Основной тёмный | `#10344C` | Основной тёмный фон, типографика на светлом фоне |
| 🔷 **Blue** | Фирменный синий | `#0C6FA6` | Акцентные спирали знака, интерактивные элементы, ссылки |
| 🟨 **Gold** | Фирменный золотой | `#E3A417` | Акцентные спирали знака, бейджи ИИ, статусы внимания |
| ⬜ **Light** | Основной светлый | `#ECF2F5` | Светлый фон карточек, подложек и документации |

- **Шрифтовая гарнитура:** `Onest`
- **Логотипы (SVG):**
  - Полный логотип (для светлого фона): [`assets/logo03.svg`](./assets/logo03.svg)
  - Полный логотип (для тёмного фона Navy): [`assets/logo02.svg`](./assets/logo02.svg)
  - Полный логотип (монохромный белый): [`assets/logo01.svg`](./assets/logo01.svg)
  - Эмблема-розетка (цветная): [`assets/logo06.svg`](./assets/logo06.svg) · (для тёмного фона): [`assets/logo05.svg`](./assets/logo05.svg) · (белая): [`assets/logo04.svg`](./assets/logo04.svg)
  - Текстовый знак (`Tungo`): [`assets/logo07.svg`](./assets/logo07.svg) · [`assets/logo08.svg`](./assets/logo08.svg) · [`assets/logo09.svg`](./assets/logo09.svg)

---

<div align="center">
  <sub>© 2026 <b>Tungo AI</b> (<a href="https://tungo.kz">tungo.kz</a>) · Создано для автоматизации бухгалтерии и финансов в Казахстане 🇰🇿</sub>
</div>
