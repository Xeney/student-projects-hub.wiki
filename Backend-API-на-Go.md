#### 🚀 **Запуск сервера**
```bash
# Перейдите в директорию backend
cd backend

# Установите зависимости
go mod tidy

# Запустите сервер
go run main.go
```

Сервер запустится на `http://localhost:8080`

#### 🌐 **Доступные эндпоинты API**

| Метод | Эндпоинт | Описание | Статус |
|-------|----------|----------|---------|
| GET | `/api/projects` | Получить список всех проектов | ✅ Реализовано |
| GET | `/api/projects/:id` | Получить конкретный проект по ID | ✅ Реализовано |
| POST | `/api/projects` | Создать новый проект | ✅ Реализовано |
| PUT | `/api/projects/:id` | Обновить существующий проект | ✅ Реализовано |
| DELETE | `/api/projects/:id` | Удалить проект | ✅ Реализовано |

#### 📋 **Структура проекта (Backend)**
```
backend/
├── main.go                 # Точка входа, конфигурация сервера
├── go.mod                  # Файл модуля Go
├── go.sum                  # Зависимости
├── models/                 # Модели данных
│   └── project.go          # Структуры Project, CreateProjectRequest
├── handlers/               # Обработчики HTTP запросов
│   └── project_handler.go  # CRUD операции для проектов
└── README.md               # Документация backend
```

#### 📊 **Модель данных**
```go
type Project struct {
    ID          int       `json:"id"`           // Уникальный идентификатор
    Title       string    `json:"title"`        // Название проекта
    Description string    `json:"description"` // Описание проекта
    Author      string    `json:"author"`      // Автор проекта
    CreatedAt   time.Time `json:"created_at"`  // Дата создания
}
```

#### 🔧 **Примеры запросов**

**1. Создание проекта (POST):**
```bash
curl -X POST http://localhost:8080/api/projects \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Мой проект",
    "description": "Описание моего проекта",
    "author": "Имя автора"
  }'
```

**2. Получение всех проектов (GET):**
```bash
curl http://localhost:8080/api/projects
```

**3. Обновление проекта (PUT):**
```bash
curl -X PUT http://localhost:8080/api/projects/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Обновленное название",
    "description": "Обновленное описание",
    "author": "Обновленный автор"
  }'
```

**4. Удаление проекта (DELETE):**
```bash
curl -X DELETE http://localhost:8080/api/projects/1
```

#### ⚙️ **Технические особенности**

- **Фреймворк:** Gin Web Framework
- **Хранение данных:** Временное хранение в памяти (будет заменено на SQLite)
- **Валидация:** Базовая валидация обязательных полей
- **CORS:** Настроен для работы с фронтендом
- **Формат данных:** JSON

#### 🧪 **Тестирование API**

Для тестирования можно использовать:
1. **cURL** (командная строка)
2. **Postman** или **Insomnia**
3. **Браузер + DevTools Console**
4. **PowerShell** (для Windows)

Пример PowerShell:
```powershell
# Создание проекта
$body = @{
    title = "Тестовый проект"
    description = "Описание проекта"
    author = "Автор"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8080/api/projects" -Method Post -ContentType "application/json" -Body $body
```

#### 📝 **Логирование**

При запуске сервер выводит:
```
Сервер запущен на http://localhost:8080
Доступные эндпоинты:
  GET    /api/projects      - получить список проектов
  GET    /api/projects/:id  - получить проект по ID
  POST   /api/projects      - создать новый проект
  PUT    /api/projects/:id  - обновить проект
  DELETE /api/projects/:id  - удалить проект
```

#### 🔄 **Состояние разработки**

**✅ Завершено:**
- Полный CRUD функционал (Create, Read, Update, Delete)
- Базовая валидация данных
- Обработка ошибок (400, 404)
- CORS настройка

**🚧 В разработке:**
- Интеграция с SQLite базой данных