# ConstitutionRF

**ConstitutionRF** — это Android-приложение для чтения статей Конституции Российской Федерации.

## Основные возможности
- Просмотр всех 137 статей Конституции
- Загрузка текста статей с сайта constitution.ru
- Кэширование данных в локальной базе
- Добавление статей в избранное
- Быстрый переход по номеру статьи

## Архитектура
Приложение реализовано с использованием архитектуры **MVVM**:
- View (Fragments)
- ViewModel
- Repository
- Room Database

## Технологии
- Kotlin
- AndroidX
- Room (SQLite)
- ViewModel + LiveData
- RecyclerView
- Jsoup (парсинг HTML)