## Обзор приложения

**Pharmacy App** — мобильный Android-клиент для платформы онлайн-аптеки.  
Стек: **Kotlin**, **Jetpack Compose**, **Room (SQLite)**, **Retrofit**, **OkHttp**, **Flow**, **MVVM**, **Repository Pattern**.

Приложение реализует:
- просмотр каталога товаров (лекарств)
- поиск и фильтрацию по категории
- просмотр деталей товара и изображения
- добавление/удаление из избранного
- обновление данных из FastAPI backend

---

## Ключевые архитектурные принципы

- **Clean Architecture** — разделение на Presentation, Domain, Data
- **MVVM** — UI взаимодействует только с ViewModel
- **Repository Pattern** — единая точка доступа к данным
- **Single Source of Truth** — актуальные данные хранятся в Room
- **Reactive UI** — экраны обновляются автоматически через Flow
- **Manual Dependency Injection** — зависимости создаются в `Application`

---

## Слои архитектуры

### Presentation Layer (UI)
Отвечает за отображение и пользовательское взаимодействие.

Компоненты:
- `MainActivity`
- Экраны: `Home`, `Catalog`, `Product Details`, `Favorites`
- `Navigation Compose` для роутинга
- `ViewModel` как источник состояния UI

---

### ViewModel Layer

- хранит `UiState` для каждого экрана
- подписывается на данные из репозитория через Flow
- выполняет операции: поиск, загрузка деталей, избранное, обновление каталога

Примеры ViewModel:
- `CatalogViewModel`
- `ProductDetailsViewModel`
- `FavoritesViewModel`

---

### Domain Layer
Содержит бизнес-правила и интерфейсы для работы с данными.

Основной контракт приложения:
- получение всех товаров
- получение избранных
- получение товара по ID
- обновление данных из backend

---

### Data Layer

**Remote Data Source**
Отвечает за работу с backend API.

Используемые технологии:
- Retrofit для HTTP-запросов
- Gson для сериализации
- OkHttp Logging Interceptor для отладки сетевых запросов

Компоненты:
- `ApiService`
- DTO-модели для товара и изображения

Компоненты:
- `AppDatabase`
- `ProductEntity`
- `ProductDao`

---

### Repository Layer
Объединяет Remote и Local источники и предоставляет данные в UI.

Особенности:
- получает данные из FastAPI
- кэширует их в Room
- отдаёт UI только из локальной БД
- обновление каталога происходит методом `refreshProducts()`

---

## Структурная схема архитектуры

```text
┌──────────────────────────────┐
│        Presentation (UI)    │
│        Jetpack Compose      │
│  Home / Catalog / Details / │
│        Favorites Screen     │
└───────────────▲──────────────┘
                │ UI Events / State
                │
┌───────────────┴──────────────┐
│        ViewModel Layer       │
│     UiState + App Logic      │
└───────────────▲──────────────┘
                │ Flow Data
                │
┌───────────────┴──────────────┐
│        Repository Layer     │
│  ProductRepositoryImpl      │
└───────────────▲──────────────┘
                │
                │ HTTP Requests (Retrofit/OkHttp)
                │
┌───────────────┴──────────────┐
│        FastAPI Backend       │
│  /api/items, /api/orders,    │
│  /api/users, /image upload   │
└──────────────────────────────┘

