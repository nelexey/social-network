# Social Network Django Project

Базовый Django проект для создания социальной сети.

## Структура проекта

```
windsurf-project/
├── social_network/          # Основной проект Django
│   ├── __init__.py
│   ├── settings.py         # Настройки проекта
│   ├── urls.py            # URL маршрутизация
│   └── wsgi.py
├── users/                 # Приложение для управления пользователями
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
├── venv/                  # Виртуальное окружение
├── requirements.txt       # Зависимости проекта
└── README.md             # Этот файл
```

## Установка и запуск

### 1. Активация виртуального окружения

```bash
source venv/bin/activate
```

### 2. Установка зависимостей

```bash
pip install -r requirements.txt
```

### 3. Миграции базы данных

```bash
python manage.py makemigrations
python manage.py migrate
```

### 4. Создание суперпользователя (опционально)

```bash
python manage.py createsuperuser
```

### 5. Запуск сервера разработки

```bash
python manage.py runserver
```

Сервер будет доступен по адресу: http://127.0.0.1:8000/

## Настройки

- **Язык**: Русский (ru)
- **Часовой пояс**: Europe/Moscow
- **База данных**: SQLite (для разработки)
- **Django версия**: 4.2.7

## Дальнейшие шаги

1. Создание моделей пользователей в приложении `users`
2. Настройка URL маршрутизации
3. Создание шаблонов и представлений
4. Добавление статических файлов (CSS, JS)
5. Настройка медиа файлов для загрузки изображений

## Полезные команды

```bash
# Создание нового приложения
python manage.py startapp app_name

# Миграции
python manage.py makemigrations
python manage.py migrate

# Сбор статики
python manage.py collectstatic

# Запуск shell
python manage.py shell
```
