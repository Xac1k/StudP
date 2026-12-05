# API учебного портала РУМТ — персональное расписание

Базовый URL: `https://portal.rumt.university`  
Веб-страница: `/app/timetable/personal`  
Проверено: 2 декабря 2026 года, в авторизованной вкладке Chromium. Это внутреннее API веб-клиента, а не опубликованный контракт: пути, поля и вход могут измениться. Примеры ниже не содержат реальных идентификаторов пользователей, cookies или персональных данных.

## Что использовать в Android-приложении

| Метод и путь | Назначение | Проверка |
| --- | --- | --- |
| `GET /api/v1/logged-user/get` | Текущий пользователь; забрать числовой `userId` | `200` в сессии, `401` без неё |
| `POST /api/v1/meeting/personal/list` | Занятия текущего пользователя за период | `200` в сессии, `401` без неё |
| `GET /api/v1/user-calendar/calendar/file/get` | Скачать персональный календарь в формате iCalendar | `200`, `text/calendar; charset=UTF-8`, содержит `VCALENDAR` и `VEVENT` |
| `GET /api/v1/user-calendar/settings/get` | Настройки экспорта календаря | `200`, JSON вида `{"isEnabled": true}` |
| `GET /api/v1/user-calendar/link/get` | Ссылка экспорта календаря | `200`, JSON вида `{"link": "…"}`; доступность ссылки вне сессии не проверялась |
| `POST /api/v1/meeting-template/list` | Шаблон недели, не фактическое персональное расписание | `200`, запрос `{"weekTemplateId": <число>}`; ответ `{"meetingTemplates": [...]}` |

Для первого релиза достаточно `logged-user/get` и `meeting/personal/list`. Если нужен только календарь без карточек преподавателей и аудиторий, можно начать с импорта `.ics`. Ссылку экспорта считай секретной: не отправляй её в аналитику и не записывай в логи. Настройки экспорта не изменялись.

## Вход и сессия

Успешный вход через **Login** подтверждён по сохранённому журналу Network без перезагрузки страницы. Это HTML-форма и cookie-сессия, не JSON-обмен токенами.

1. **`GET /view/login` → `200 text/html`.** Возьми из формы значение скрытого поля `_csrf_token`. Используй один и тот же `CookieJar` для загрузки формы, отправки и дальнейших API-запросов. В наблюдавшейся цепочке сервер выдал предавторизационную cookie `sid` на `GET /` → `302 /view/login`; сама страница входа новую cookie не установила. Если прямой `GET /view/login` не даёт `sid`, начни с `GET /` и проследуй по редиректу.
2. **`POST /view/login`** с `Content-Type: application/x-www-form-urlencoded`. Подтверждены четыре поля:

   | Поле | Значение |
   | --- | --- |
   | `identifier` | Email пользователя |
   | `password` | Пароль, введённый пользователем |
   | `_csrf_token` | Значение из HTML-формы, полученной в той же сессии |
   | `auth_type` | `default` |

3. **При успешном входе** ответ на POST был `302 Location: /` и содержал `Set-Cookie: sid=…; Path=/; Secure; HttpOnly; SameSite=None`. `CookieJar` должен обработать `Set-Cookie` и на ответе `302`. Браузер продолжил GET-запросами: `/` → `302 /view/login` → `302 /app/timetable/personal` → `304` (использован кэш). Маршрут после входа может зависеть от состояния браузера; не определяй успех по одному `302` или конечному URL.
4. **Подтверди вход через `GET /api/v1/logged-user/get`.** После редиректов браузер получил `200` и сведения о пользователе, отправив `sid` в `Cookie`; `401` означает, что сессия не подтверждена. В захвате с `sid` также присутствовали сторонние для этого сценария cookies; минимальный набор для работы API отдельно не проверялся.

- API-запросы веб-клиента содержат `X-Requested-With: FetchApiRequest`, а JSON POST — также `Content-Type: application/json`. `Authorization: Bearer …` не наблюдался. В более раннем захвате API-запросов имя cookie отличалось (`id`), поэтому не хардкодь имя: сохраняй то, что выдал сервер.
- **Kotlin / OkHttp:** используй один клиент с `CookieJar` и `FormBody` для четырёх полей выше. Не встраивай cookies из браузера, не сохраняй пароль и не логируй тело формы, `Cookie` или `Set-Cookie`. Поведение при неверном пароле не проверялось.
- **Выход:** браузер вызвал `GET /api/v1/logout` → `302 /`; сервер прислал `Set-Cookie` для `sid` с `Max-Age=0`. Затем `/` перенаправил на `/view/login`. При выходе также очисти локальные данные сессии приложения.
- Для интеграции предпочтителен официальный способ входа, если портал его предоставит. На `401` предложи войти снова; `403` обрабатывай как отказ в доступе. Для `419` веб-клиент предусматривает отдельную ветку, но фактический ответ не проверялся.
- Из ответа `logged-user/get` для расписания нужен только `userId`. Также наблюдались `firstName`, `lastName`, `middleName`, `identifier` (строки) и `roles` (массив строк).

## `POST /api/v1/meeting/personal/list`

```http
POST /api/v1/meeting/personal/list HTTP/1.1
Host: portal.rumt.university
Content-Type: application/json
X-Requested-With: FetchApiRequest
```

```json
{
  "startDateTime": 1795986000,
  "endDateTime": 1796590799,
  "userId": 123
}
```

- `startDateTime` и `endDateTime` — **Unix-время в секундах**, не миллисекундах. В примере веб-клиент запрашивал период с 30 ноября 2026 00:00:00 до 6 декабря 2026 23:59:59 в `Europe/Moscow`. Для запросов за неделю формируй границы в нужной зоне, затем переводи их в `epochSecond`. Отдельное поведение сервера ровно на границе не проверялось.
- `userId` — ID текущего пользователя из `logged-user/get`; `123` здесь вымышленный. Чтение расписания других пользователей не проверялось.
- Параметры `date` и `type=day|week` относятся к маршруту веб-страницы, а не к телу API-запроса.

Структура ответа (`200 application/json`), пример с вымышленными значениями:

```json
{
  "meetings": [
    {
      "meetingId": "00000000-0000-0000-0000-000000000001",
      "meetingName": "Пример занятия",
      "locationId": 12,
      "startDateTime": 1796018400,
      "endDateTime": 1796023800,
      "teacherIds": [34],
      "groupIds": [56],
      "subgroupIds": [],
      "subjectId": 78,
      "lessonType": "<строка от сервера>",
      "themeAttachments": [],
      "homeworkAttachments": [],
      "weekTemplateId": 90,
      "createdAt": 1795986000
    }
  ],
  "locations": [{"locationId": 12, "locationName": "101", "building": "Корпус 1"}],
  "teachers": [{"teacherId": 34, "teacherFirstName": "Имя", "teacherLastName": "Фамилия", "teacherMiddleName": "Отчество"}]
}
```

`locations` и `teachers` — справочники в том же ответе: сопоставляй `locationId` и `teacherIds` по ID. Не предполагай, что у занятия только одна группа или один преподаватель. Храни `lessonType` строкой: полный список значений не подтверждён. В наблюдавшихся занятиях массивы вложений были пустыми, поэтому тип их элементов нельзя вывести из примера. Обязательность и допустимость `null` для всех полей не подтверждены.

## Заготовка для Kotlin

DTO ниже описывают только поля, нужные для экрана расписания. Настрой `kotlinx.serialization` с `ignoreUnknownKeys = true`, чтобы остальные поля не ломали разбор. Для HTTP-клиента с сессией настрой хранилище cookies и не логируй заголовки с учётными данными.

```kotlin
import java.time.Instant
import java.time.LocalDate
import java.time.ZoneId
import kotlinx.serialization.Serializable

@Serializable
data class PersonalScheduleRequest(
    val startDateTime: Long,
    val endDateTime: Long,
    val userId: Long,
)

@Serializable
data class PersonalScheduleResponse(
    val meetings: List<Meeting> = emptyList(),
    val locations: List<Location> = emptyList(),
    val teachers: List<Teacher> = emptyList(),
)

@Serializable
data class Meeting(
    val meetingId: String,
    val meetingName: String,
    val startDateTime: Long,
    val endDateTime: Long,
    val locationId: Long? = null,
    val teacherIds: List<Long> = emptyList(),
    val lessonType: String? = null,
)

@Serializable
data class Location(val locationId: Long, val locationName: String, val building: String? = null)

@Serializable
data class Teacher(
    val teacherId: Long,
    val teacherFirstName: String,
    val teacherLastName: String,
    val teacherMiddleName: String? = null,
)

fun weekRequest(monday: LocalDate, userId: Long): PersonalScheduleRequest {
    val zone = ZoneId.of("Europe/Moscow")
    val start = monday.atStartOfDay(zone).toEpochSecond()
    val nextWeek = monday.plusWeeks(1).atStartOfDay(zone).toEpochSecond()
    return PersonalScheduleRequest(start, nextWeek - 1, userId)
}

fun Meeting.startInMoscow() =
    Instant.ofEpochSecond(startDateTime).atZone(ZoneId.of("Europe/Moscow"))
```

## Мои предметы: группы, предметы и оценки

Проверено в авторизованной сессии: открыл группу, предмет, вкладки «Успеваемость» и «Итоговые оценки». Все перечисленные ниже запросы вернули `200`. Это возможности проверенной учётной записи, а не гарантия для всех ролей. Все POST в этом разделе — JSON; используйте сессионные cookies и `X-Requested-With: FetchApiRequest`.

### Группы и предметы

| Запрос | Тело запроса | Ответ |
| --- | --- | --- |
| `POST /api/v1/user/group/list` | `{"userIds":[123]}` — свой ID из `logged-user/get` | `userGroupList[]`: `userId`, `groupList[]` с `groupId`, `name`, `course`, `stream` |
| `POST /api/v1/group/name/get` | `{"groupId":456}` | `groupName` |
| `POST /api/v1/group/subject-teachers/list` | `{"groupId":456}` | `subjectTeachers[]`: `subject` (`subjectId`, `name`, `description`) и `teachers[]` (`userId`, `firstName`, `secondName`, `middleName`) |
| `POST /api/v1/subject/name/get` | `{"subjectId":789}` | `subjectName` |

Маршруты веб-интерфейса: `/app/performance/groups` → `/app/performance/groups/{groupId}/subjects` → `/app/performance/groups/{groupId}/subjects/{subjectId}/evaluations`. ID групп, предметов и пользователей — числа; значения в примерах вымышлены.

### Текущие оценки за задания

Основной запрос — `POST /api/v1/users-tasks/list` с `{"groupId":456,"subjectId":789}`. Ответ содержит:

- `students[]`: `userId`, `firstName`, `secondName`, `middleName`.
- `tasks[]`: `taskId` (строка), `title`, `isOptional`, `maxEvaluation` (число), `createdAt` (число), `evaluations[]`.
- Элемент `evaluations[]`: `userId` (число), `value` (число), `expression` (строка), `isPenalty` (boolean).
- `themes[]`: в проверенном ответе массив был пуст; структура элементов не подтверждена.

Для личного экрана выбирай записи `task.evaluations` по своему `userId`. Отсутствие записи не означает ноль. Не сохраняй и не показывай данные одногруппников в личном экране. `GET /api/v1/subject-assessment-settings/subject/{subjectId}/group/{groupId}/get` возвращает `settings.canStudentViewGroupmates` и `settings.canStudentChangeScores` (boolean). Эти флаги не заменяют серверную проверку прав; изменение оценок не тестировалось.

### Аттестации и итоговые оценки

В веб-интерфейсе вкладка «Итоговые оценки» использует маршрут с окончанием `/final-evaluations`.

| Запрос | Тело запроса | Ответ |
| --- | --- | --- |
| `GET /api/v1/attestation/list` | — | `attestations[]`: `attestationId` (строка), `attestationName`, `endDateTime` (число), `isPassed` (boolean) |
| `POST /api/v1/subject-attestation/list` | `{"groupId":456,"subjectId":789}` | `subjectAttestations[]`: `subjectAttestationId`, `attestationId` (строки), `subjectId`, `passingScore`, `maxScore` (числа) |
| `POST /api/v1/student-attestation/list` | `{"groupId":456,"subjectAttestationIds":["<ID аттестации предмета>"]}` | `studentAttestations[]`: `subjectAttestationId`, `userId`, `score` |
| `POST /api/v1/student-final-assessment/list` | `{"groupId":456,"subjectIds":[789]}` | `{"finalAssessments":[]}` в проверенном предмете; схему непустой записи не подтверждал |

Сопоставляй баллы со справочником по `subjectAttestationId`, название периода — по `attestationId`. Для личного экрана отбирай только свой `userId`. Балл аттестации и итоговая оценка — разные сущности; пустой `finalAssessments` не следует превращать в ноль.

## Чат в правом верхнем углу

При открытии панели «Сообщения» веб-клиент отдельно загружает список бесед и счётчики, а обновления получает через Centrifugo. HTTP-запросы ниже проверены с действующей сессией; отправка сообщений и отметка о прочтении не выполнялись. Имена участников, тексты сообщений и токены в документацию не попали.

| Запрос | Тело запроса | Ответ |
| --- | --- | --- |
| `GET /api/messenger/auth` | — | `{token, centrifugoToken, websocketUrl}` — все строки. Используй URL, выданный сервером, а не хардкодь его; токены не логируй. |
| `POST /api/v1/chat/list-ids` | Без тела | `{"chatIDs":["<UUID>"]}` |
| `POST /api/v1/chat/list` | `{}` | `items[]`: `id` (ID чата), `type`, `createdAt`, `unreadCount`, `lastReadMessageID`, `lastMessage`; для личного чата наблюдался `partnerData`, для группового — `title`, `description`, `membersCount`, `ownerID`, `createdBy` |
| `POST /api/v1/chat/list-view` | `{}` при открытии панели | `chats[]`: `chatID`, `lastReadMessageID`, `unreadMessagesCount` |
| `POST /api/v1/chat/{chatID}/messages/list` | `{"direction":"TO_OLDEST","limit":5}` — проверено; `lastMessageID` — курсор из веб-клиента | `{items, total}`. В проверенных сообщениях: `id`, `authorId`, `text`, `type` (строки), `createdAt` (число), `attachments` (массив). Схема может зависеть от `type`. |
| `POST /api/v1/chat/members/list` | `{"includeDeleted":false,"items":[{"chatID":"<UUID>","memberIDs":["<ID участника>"]}]}` — форма запроса | `items[]`: `id`, `firstName`, `lastName`, `middleName`, `login`, `role`, `status` |
| `POST /api/v1/centrifuge/subscribe` | `{"channels":["<имя канала>"],"client":"<ID подключения>"}` | `channels[]`, у каждого `channel` и `token`. Полный цикл WebSocket из Android не проверялся. |

- Для MVP достаточно `chat/list` → `messages/list`. В коде веб-клиента есть оба направления пагинации, `TO_OLDEST` и `TO_NEWEST`; в исследовании проверена первая страница `TO_OLDEST` без курсора. Не считай, что история содержит только пользовательский текст: веб-клиент также обрабатывает системные события.
- На наблюдавшихся HTTP-запросах чата были cookies и `X-Requested-With: FetchApiRequest`, без заголовка `Authorization`. Минимальный набор cookies не выделялся. `GET /api/v1/chat/unread-count` на этой сессии вернул `404`; для списка бесед доступны счётчики из `chat/list` и `chat/list-view`.
- Пути `POST /api/v1/chat/{chatID}/messages/change-last-read` и `POST /api/v1/chat/{chatID}/messages/send` найдены в коде веб-клиента, но не проверялись. Не вызывай их на экране, который должен только загружать историю.
