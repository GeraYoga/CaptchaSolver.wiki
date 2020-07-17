<h1 align="center">Добро Пожаловать на CaptchaSolver wiki!</h1>

## Solver API
> Инициализация Solver
* Solver(string key, string pingBackUrl = null, bool debugger = false)
 * # Методы
   * [SimpleSolver] `async Task<string> SolveCaptchaAuto(string imageUrl)`<br>
    Возвращает текст решенной капчи или пустую строку в случае неудачи.
   * [SimpleSolver] `async Task<string> SolveCaptchaCallBack(string imageUrl)`<br>
    Возвращает OK_REPORT_RECORDED если удалось отправить запрос на решение капчи, ответ будет отправлен на pingBackUrl.
   * [SimpleSolver] `async Task<string> SendCaptchaImage(string imageUrl)`<br>
    Возвращает ID капчи после загрузки на сервер, в случае неудачи пустую строку.
   * [SimpleSolver] `async Task<string> SolveCaptcha(string imageId, byte retrySec = 5, byte retryCount = 5)`<br>
    Возвращает текст решенной капчи или пустую строку в случае неудачи.
   * [TextCaptchaSolver] `async Task<string> SolveCaptchaAuto(string text)`<br>
    Возвращает текст решенной капчи или пустую строку в случае неудачи.
   * [TextCaptchaSolver] `async Task<string> SolveCaptchaCallBack(string text)`<br>
    Возвращает OK_REPORT_RECORDED если удалось отправить запрос на решение капчи, ответ будет отправлен на pingBackUrl.
   * [TextCaptchaSolver] `async Task<string> SendCaptchaText(string text)`<br>
    Возвращает ID капчи после загрузки на сервер, в случае неудачи пустую строку.


