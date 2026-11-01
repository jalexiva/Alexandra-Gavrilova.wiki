UML Sequence процесса подачи заявки на преподавание

<img width="1602" height="896" alt="image" src="https://github.com/user-attachments/assets/20cf4230-098c-4663-b0a2-cc6c75c3eb22" />

`````@startuml
actor Кандидат
participant "Веб-приложение преподавателя" as Frontend
participant "Backend U-Verse" as Backend
database "Файловое хранилище" as ФХ
database "База данных" as БД
queue "Брокер сообщений" as Брокер
Кандидат -> Frontend : Заполняет данные на форме
activate Frontend
Frontend -> Frontend: Проверить ФЛК
Frontend --> Кандидат: Разблокировка возможности отправки заявки
deactivate Frontend
Кандидат -> Frontend : Отправить заявку

activate Frontend

loop для всех файлов, полученных в заявке
Frontend -> Frontend: Сформировать ключ идемпотетности для сохранения файла
Frontend -> Backend: Отправить запрос на создание заявки POST /files
activate Backend
Backend -> Backend: Проверить формат и размер файла
Backend -> ФХ: Сохранить файл
activate ФХ
ФХ -> ФХ: Сохранить файл
ФХ --> Backend: Ссылка на файл
deactivate ФХ
Backend --> Frontend: Ссылка на файл
end

Frontend -> Backend: Отправить запрос на создание заявки POST /teaching_applications
Backend -> БД: Сохранить заявку
activate БД
БД -> БД: Сохранить заявку
БД --> Backend: Заявка сохранена
deactivate БД
Backend ->> Брокер: Отправить запрос для отправки Unisender e-mail уведомления Модератору
Backend ->> Брокер: Отправить запрос для отправки Unisender e-mail уведомления Кандидату
Backend --> Frontend: Заявка сохранена
deactivate Backend
Frontend -> Frontend: Открыть модальное окно с информацией, что заявка успешно создана
Frontend --> Кандидат: Заявка успешно создана
deactivate Frontend`````

https://www.plantuml.com/
