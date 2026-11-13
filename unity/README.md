# Support Gate — Unity

Клиент Support Gateway и форма обращения в поддержку. Справочник категорий,
лимиты вложений и язык приходят с сервера (`GET /v1/form`), поэтому меняются без
релиза игры.

## Сборки

| Сборка | Что в ней | От чего зависит |
| --- | --- | --- |
| `Hooligapps.SupportGate.Core` | клиент, модели, транспорт, токен | — |
| `Hooligapps.SupportGate.UI` | презентер и интерфейсы вью | Core |
| `Hooligapps.SupportGate.Prefabs` | компоненты готовых белого и чёрного префабов | Core, UI, UnityEngine.UI |
| `Hooligapps.SupportGate.UI.UGUI` | форма на uGUI | Core, UI |
| `Hooligapps.SupportGate.UI.UIToolkit` | форма на UI Toolkit | Core, UI |

Зависимость только вниз: рендерер знает про презентер, презентер — про клиент,
клиент — ни про что. Если форма в игре своя, берите один Core.

## Установка

В `Packages/manifest.json`:

```json
"com.hooligapps.supportgate": "https://github.com/hooligapps/support-gate-sdk.git?path=/unity#v0.4.0"
```

Пакету нужен `com.unity.nuget.newtonsoft-json` — он подтянется как зависимость.

URL без `#<тег или коммит>` берёт `main`; уже установленный пакет закреплён
в `Packages/packages-lock.json`. Для обновления снова добавьте тот же URL
через **Add package from git URL** либо укажите новый коммит после `#` в URL
(см. [Locked Git dependencies](https://docs.unity3d.com/2021.3/Documentation/Manual/upm-git.html)).

## Готовые uGUI-префабы

Белое окно и его чёрный Prefab Variant поставляются в
[`SupportGate-UGUI.unitypackage`](../dist/SupportGate-UGUI.unitypackage).
Компоненты входят в UPM-пакет начиная с версии `0.4.0`.
Для этого архива установите SDK по тегу `v0.4.0`.
[Инструкция](../docs/unity-ugui-prefabs.md) описывает зависимости при открытии,
файловый пикер, создание вариантов, обновление и экспорт.
Sample **uGUI host** создаёт экземпляр выбранного префаба и освобождает его при закрытии.

## Самый короткий путь: форма в браузере

Шлюз держит страницу `/form` с той же веб-формой, что у веб-игр. Игра открывает
её в системном браузере — работает на iOS, Android, десктопе и в WebGL, без
плагинов и WebView, а файлы игрок выбирает диалогом браузера:

```csharp
SupportGateBrowser.Open("https://support.flushee.work", sessionToken);
```

Токен уходит во фрагменте адреса (`/form#token=…`): в запрос и в логи сервера
он не попадает, страница стирает его из адресной строки сразу. Пока игрок
пишет, страница сама продлевает сессию через шлюз (до 3 часов); если и это
не удалось — просит открыть страницу из игры заново. Чего нет: результата
отправки в игре (браузер — отдельный процесс) и скриншота игры — снимок делает
сам игрок.

Форма внутри игры (uGUI / UI Toolkit ниже) нужна, когда окно должно быть в
самой игре: консоли, свой UI, событие `Completed` для аналитики.

## Минимум

```csharp
using Hooligapps.SupportGate;
using Hooligapps.SupportGate.UI;
using Hooligapps.SupportGate.UI.UIToolkit;
using UnityEngine.UIElements;

var session = SupportGateSession.FromProvider(RequestToken);
var client = new SupportGateClient("https://support.flushee.work", session);
var view = new SupportGateFormElement();            // или SupportGateFormView для uGUI

_presenter = new SupportGateFormPresenter<VisualElement>(client, view, host, this);
_presenter.Completed += result => Analytics.Log("support", result.ToString());
_presenter.Open();
```

`host` — адаптер к модальной системе игры (`ISupportGateModalHost<TRoot>`).
Готовые примеры — в Samples, стенд со всеми состояниями — `../unity-demo`.

### Итог показа

`Completed` приходит с `SupportGateFormResult`: `Sent` — один раз, с `Ticket`
(`TicketId`, `IssueKey`, если доставка в Jira уже прошла); `Error` — на каждую
неудачную попытку, со `Stage` (`Load` — не загрузился справочник, `Submit` — не
ушло обращение) и `Error` (`Kind`, `HttpStatus`, `Code`, `Message`); `Closed` —
только если окно закрыли, так ничего и не отправив. Ошибки вложений сюда не
попадают: игрок убирает файл и продолжает. Отдельные события `Submitted`,
`Failed`, `HostRefused`, `Closed` тоже есть.

### Язык

Строки окна приходят с сервера вместе со справочником (`strings` в
`/v1/form`) уже на языке игрока — по `locale` из токена и `Accept-Language`;
в пакете только английский, на экран загрузки и на случай, когда форму получить
не удалось. Множественное число и подстановки — ICU MessageFormat
(`SupportGateMessageFormat`), категории plural считаются по CLDR для языков,
которые отдаёт шлюз. `direction: rtl` (арабский) зеркалит форму: UI Toolkit —
классом `sg-rtl` в USS, uGUI — выравниванием подписей; раскладку рядов префаба
игра зеркалит сама.

Если у игры своя локализация — присвоить `presenter.Strings` до `Open()`, тогда
серверные строки игнорируются.

### Токен сессии

Токен выпускает **бэкенд игры** своим секретом: JWT HS256, 15 минут. Секрет игры
и учётки Jira в клиент не попадают никогда.

```csharp
private IEnumerator RequestToken(Action<string> onToken)
{
    // запрос к своему бэкенду
    yield return ...;
    onToken(token);
}
```

Если сервис ответил 401, клиент спросит токен ещё раз и повторит запрос сам:
провайдер с причиной (`SupportGateTokenRenewal`) на
`SupportGateTokenReason.Expired` должен сбросить кэш и выпустить новый. Когда
игра отдаёт тот же токен или сессия создана `FromToken`, клиент продлевает её
через `POST /v1/session/refresh` (до 3 часов от выпуска). Ошибка доходит до
формы только если не помогло и это.

В токене: `iss` — игра, `sub` — игрок, `ctx` — контекст (`locale`, `platform`,
`game_version`, …). `ctx.email` предзаполняет редактируемое поле почты. При
отправке `email` из формы обязателен и используется как адрес для ответа;
подстановки из токена нет. JWT при правке адреса менять не нужно. Пароли,
токены и данные карт в `ctx` не принимаются. `tags` (список) становятся метками
тикета в Jira — сегмент, плательщик, канал: это знает бэкенд игры, а не форма.
Игроку метки не видны.

### Вложения

В Unity нет встроенного диалога выбора файла в рантайме, а плагины у каждой игры
свои, поэтому пакет его не делает: плитка «Добавить файлы» поднимает событие,
а игра отвечает файлом.

```csharp
_presenter.AttachRequested += () => StartCoroutine(Capture());
...
_presenter.AttachFile("screenshot.png", "image/png", bytes);
```

Откуда взять байты — решает игра: на мобильных это галерея или файловый пикер
(NativeGallery, NativeFilePicker), на десктопе — StandaloneFileBrowser, в
редакторе — `EditorUtility.OpenFilePanel` (так сделано в `../unity-demo`),
самый простой вариант — скриншот `ScreenCapture.CaptureScreenshotAsTexture()`.
PNG и JPEG форма показывает плиткой с превью, остальные — расширением.

Для готового uGUI-префаба передайте обработчик выбора в `CreatePresenter`:
подробный пример сигнатуры `pickFile` и жизненного цикла окна приведён в
[инструкции по префабам](../docs/unity-ugui-prefabs.md#вложения). Если
обработчик не передан, блок вложений скрывается. Сам SDK не включает файловые
пикеры для Android или Windows: их подключает приложение.

При реализации пикера учитывайте следующее:

- Android: используйте системный выбор документа или подходящий плагин. При
  собственном Java-мосте не обязательно передавать содержимое файла через
  `AndroidJavaProxy`: в одном тесте Order это заняло около 9 секунд даже для
  JPEG размером около 182 КБ. В том же тесте передача пути к временному файлу
  в закрытом кеше приложения и последующее чтение в Unity прошли значительно
  быстрее. Это результат одного устройства, а не гарантия для всех устройств.
  Удаляйте временный файл после чтения, ошибки или отмены и предусмотрите очистку
  оставшихся файлов после завершения процесса.
- Windows: подключите системный диалог выбора файла или файловый пикер,
  совместимый с целевой сборкой, и проверьте его в самом приложении.
- До загрузки учитывайте `client.Config.Attachments`: максимальное число файлов,
  размер и допустимые MIME-типы. Не читайте файл целиком до проверки размера;
  для потоков неизвестной длины ограничивайте чтение во время копирования.
- Передавайте выбранный файл в `attach`/`AttachFile` на главном потоке Unity.
  При отмене ничего не отправляйте; после закрытия окна или смены игрока
  отклоняйте запоздалый результат и освобождайте временные ресурсы.

Файл уходит прямо в хранилище по подписанной ссылке — сервис его не проксирует,
в обращение попадает только идентификатор.

### Своя форма

Если вёрстка формы своя, нужен только клиент:

```csharp
yield return client.LoadForm(result => config = result.Value);
yield return client.UploadAttachment(name, type, bytes, result => id = result.Value.AttachmentId);
yield return client.SubmitTicket(draft, key, result => ticket = result.Value);
```

Все методы возвращают `IEnumerator`: клиент не MonoBehaviour, корутину запускает
вызывающая сторона. Результат — `SupportGateResult<T>` с `Error`, у ошибки есть
`Kind`, `HttpStatus`, `Code`, `Fields` (ошибки по полям формы), `IsTransient` и
`IsUnauthorized`.

`key` — ключ идемпотентности: повтор после сетевой ошибки с тем же ключом вернёт
то же обращение, а не создаст второе. Презентер держит ключ до успешной отправки
сам. При потере ответа или HTTP 5xx он сохраняет исходный payload и блокирует
редактирование (`SubmitUncertain`): повтор отправляет ровно тот же запрос.
После HTTP 4xx поля доступны для исправления. Свои реализации вью должны
также блокировать поля в `Sending`, `SubmitUncertain` и `Sent`.

## Тесты

`Tests/Editor` гоняются Test Runner'ом. Контрактные тесты клиента идут через
`FakeTransport` и не ходят в сеть; тесты презентера запускаются как `[UnityTest]`
в play mode — им нужен MonoBehaviour для корутин.
