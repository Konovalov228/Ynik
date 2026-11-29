# 4. Модель данных

## 4.1. Основные сущности

| Сущность | Ключевые поля | Назначение |
|---|---|---|
| Department | id, name, parent_id | Организационная структура |
| Employee | id, department_id, full_name, position | Сотрудник |
| User | id, employee_id, login, password_hash, active | Учетная запись |
| Role | id, name | Роль |
| UserRole | user_id, role_id | Назначение ролей |
| Document | id, doc_type, reg_number, reg_date, subject, status, owner_id | Карточка документа |
| DocumentVersion | id, document_id, version_no, file_id, created_at | Версия файла |
| FileObject | id, storage_key, checksum, mime_type, size | Метаданные файла |
| Correspondent | id, name, address, contact | Корреспондент |
| Assignment | id, document_id, author_id, assignee_id, due_date, status | Поручение |
| Resolution | id, document_id, manager_id, text, created_at | Резолюция |
| Approval | id, document_id, approver_id, decision, comment, decided_at | Согласование |
| CaseFile | id, index_code, title, retention_period, status | Номенклатурное дело |
| CaseDocument | case_id, document_id | Связь документов с делом |
| AuditEvent | id, user_id, event_type, object_type, object_id, created_at | Аудит |

## 4.2. Связи и ограничения
- Department 1:N Employee.
- Employee 1:0..1 User.
- User M:N Role через UserRole.
- Document 1:N DocumentVersion.
- Document 1:N Assignment.
- Document 1:N Approval.
- Document N:1 Correspondent, если корреспондент указан.
- Document M:N CaseFile через CaseDocument.
- User 1:N AuditEvent.

Регистрационный номер уникален в пределах журнала и периода, определенного регламентом. Обычный пользователь не удаляет зарегистрированные документы физически: применяется архивирование или аннулирование с сохранением аудита.

## 4.3. ER-диаграмма

~~~mermaid
erDiagram
 DEPARTMENT ||--o{ EMPLOYEE : contains
 EMPLOYEE ||--o| USER : has
 USER ||--o{ USER_ROLE : assigned
 ROLE ||--o{ USER_ROLE : includes
 USER ||--o{ AUDIT_EVENT : creates
 CORRESPONDENT ||--o{ DOCUMENT : sends_or_receives
 EMPLOYEE ||--o{ DOCUMENT : owns
 DOCUMENT ||--o{ DOCUMENT_VERSION : has
 FILE_OBJECT ||--o{ DOCUMENT_VERSION : stores
 DOCUMENT ||--o{ ASSIGNMENT : generates
 EMPLOYEE ||--o{ ASSIGNMENT : performs
 DOCUMENT ||--o{ RESOLUTION : receives
 DOCUMENT ||--o{ APPROVAL : passes
 EMPLOYEE ||--o{ APPROVAL : decides
 DOCUMENT ||--o{ CASE_DOCUMENT : included
 CASE_FILE ||--o{ CASE_DOCUMENT : contains
~~~

## 4.4. Правила целостности
1. Идентификаторы сущностей являются первичными ключами.
2. Внешние ключи не допускают ссылок на отсутствующие записи.
3. Номер документа уникален в соответствующем журнале.
4. Версия документа уникальна в пределах карточки.
5. Дата исполнения поручения не предшествует дате создания.
6. Завершенное согласование содержит решение и дату.
7. Изменение статуса сохраняется в аудите.
