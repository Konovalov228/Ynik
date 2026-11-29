# 5. UML-модели

## 5.1. Диаграмма классов

~~~mermaid
classDiagram
 class Document {
  +UUID id
  +String registrationNumber
  +Date registrationDate
  +String subject
  +DocumentStatus status
  +register()
  +changeStatus()
  +archive()
 }
 class DocumentVersion {
  +UUID id
  +int versionNumber
  +DateTime createdAt
  +String checksum
 }
 class Employee {
  +UUID id
  +String fullName
  +String position
 }
 class Assignment {
  +UUID id
  +Date dueDate
  +String status
  +complete()
  +returnForRevision()
 }
 class Approval {
  +UUID id
  +String decision
  +String comment
  +DateTime decidedAt
 }
 class CaseFile {
  +UUID id
  +String indexCode
  +String title
  +int retentionYears
 }
 Document "1" --> "*" DocumentVersion
 Employee "1" --> "*" Assignment : assignee
 Document "1" --> "*" Assignment
 Employee "1" --> "*" Approval : approver
 Document "1" --> "*" Approval
 Document "*" --> "*" CaseFile
~~~

Диаграмма показывает ключевые классы предметной области и связи. Перечисления статусов и дополнительные классы доступа уточняются при детальном проектировании.

## 5.2. Диаграмма состояний документа

~~~mermaid
stateDiagram-v2
 [*] --> Draft
 Draft --> Registered: регистрация
 Registered --> UnderReview: передача руководителю
 UnderReview --> InExecution: резолюция назначена
 InExecution --> OnApproval: подготовлен проект ответа
 OnApproval --> InExecution: возврат на доработку
 OnApproval --> Signed: согласовано и подписано
 Signed --> Sent: отправка
 InExecution --> Completed: исполнено без ответа
 Sent --> Completed: отправка зафиксирована
 Completed --> Archived: включение в дело
 Archived --> [*]
~~~

Состояния отражают жизненный цикл карточки. Переходы доступны только пользователям с соответствующими полномочиями и при выполнении проверок.

## 5.3. Диаграмма последовательности: регистрация входящего документа

~~~mermaid
sequenceDiagram
 actor Clerk as Делопроизводитель
 participant UI as Веб-интерфейс
 participant API as Сервер приложений
 participant DB as База данных
 participant Audit as Аудит
 Clerk->>UI: Заполняет карточку и прикладывает файл
 UI->>API: POST /documents
 API->>API: Проверка прав и реквизитов
 API->>DB: Проверка уникальности номера
 DB-->>API: Результат проверки
 API->>DB: Сохранение карточки и версии
 DB-->>API: Идентификатор документа
 API->>Audit: Запись события регистрации
 API-->>UI: Карточка зарегистрирована
 UI-->>Clerk: Показ регистрационного номера
~~~

## 5.4. Диаграмма активности: исполнение поручения

~~~mermaid
flowchart TD
 A([Получено поручение]) --> B[Открыть карточку]
 B --> C[Изучить документ и срок]
 C --> D[Подготовить результат]
 D --> E{Нужен ответ?}
 E -- Да --> F[Создать проект ответа]
 F --> G[Направить на согласование]
 G --> H{Согласовано?}
 H -- Нет --> D
 H -- Да --> I[Передать на подписание]
 I --> J[Зафиксировать отправку]
 E -- Нет --> K[Внести отчет об исполнении]
 J --> L[Закрыть поручение]
 K --> L
 L --> M([Завершено])
~~~

## 5.5. Диаграмма компонентов

~~~mermaid
flowchart LR
 Browser[Web Client] --> API[Application API]
 API --> Auth[Auth and RBAC]
 API --> Docs[Document Module]
 API --> Workflow[Workflow Module]
 API --> Search[Search Module]
 API --> Notify[Notification Module]
 Docs --> DB[(Database)]
 Workflow --> DB
 Search --> DB
 Docs --> Storage[(File Storage)]
 Notify --> Mail[SMTP Gateway]
 API --> Audit[Audit Log]
~~~

## 5.6. Диаграмма развертывания

~~~mermaid
flowchart TB
 subgraph Client["Рабочее место"]
  Browser["Браузер пользователя"]
 end
 subgraph Server["Серверная инфраструктура"]
  Proxy["Reverse proxy / TLS"]
  App["Сервер приложения"]
  DB[("Сервер БД")]
  Files[("Файловое хранилище")]
  Backup[("Резервные копии")]
 end
 Browser -->|HTTPS| Proxy
 Proxy --> App
 App --> DB
 App --> Files
 DB --> Backup
 Files --> Backup
~~~
