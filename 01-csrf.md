# CSRF

## Оглавление

1. [CSRF vulnerability with no defenses](#lab-1-csrf-vulnerability-with-no-defenses)
2. [CSRF where token validation depends on request method](#lab-2-csrf-where-token-validation-depends-on-request-method)
3. [CSRF where token validation depends on token being present](#lab-3-csrf-where-token-validation-depends-on-token-being-present)
4. [CSRF where token is not tied to user session](#lab-4-csrf-where-token-is-not-tied-to-user-session)
5. [CSRF where token is tied to non-session cookie](#lab-5-csrf-where-token-is-tied-to-non-session-cookie)
6. [CSRF where token is duplicated in cookie](#lab-6-csrf-where-token-is-duplicated-in-cookie)
7. [SameSite Lax bypass via method override](#lab-7-samesite-lax-bypass-via-method-override)
8. [SameSite Strict bypass via client-side redirect](#lab-8-samesite-strict-bypass-via-client-side-redirect)
9. [SameSite Strict bypass via sibling domain](#lab-9-samesite-strict-bypass-via-sibling-domain)
10. [CSRF where Referer validation depends on header being present](#lab-10-csrf-where-referer-validation-depends-on-header-being-present)
11. [CSRF with broken Referer validation](#lab-11-csrf-with-broken-referer-validation)

## Lab 1: CSRF vulnerability with no defenses 
https://portswigger.net/web-security/csrf/lab-no-defenses

### 1. Что это за проблема
Сторонняя страница может заставить браузер вошедшего в аккаунт пользователя сменить его email без согласия. Это подделка межсайтового запроса (CSRF).

### 2. Root Cause (Почему приложение это допустило)
Обработчик `POST /my-account/change-email` определяет пользователя по сессионной cookie. В условиях лабы браузер автоматически прикладывает её и к запросу со сторонней страницы. Сервер принимает новый адрес из поля `email` без CSRF-токена или другой проверки источника запроса. Действующая сессия подтверждает личность пользователя, но сама по себе не подтверждает его намерение сменить адрес.

### 3. Impact (Что получает атакующий и что это значит для бизнеса)
В лабе подтверждена смена email жертвы на адрес, выбранный атакующим. В реальном сервисе на этот адрес могут уйти личные уведомления. Если сервис сразу использует новый email для сброса пароля без дополнительных проверок, возможен и захват аккаунта.

### 4. Как обнаружил
1. В запросе на смену email заметил, что в теле передаётся только новый адрес. CSRF-токена нет.
2. Предположил, что сервер примет запрос и со сторонней страницы, если браузер отправит сессионную cookie.
3. Гипотеза подтвердилась, когда после посещения тестовой страницы у жертвы изменился email. Именно изменение данных в аккаунте подтвердило уязвимость.

### 5. Remediation (Меры по устранению уязвимости)
- Включить встроенную CSRF-защиту фреймворка для `POST /my-account/change-email`. В форму добавлять непредсказуемый токен, привязанный к текущей сессии.
- До записи нового адреса проверять токен на сервере. Если он отсутствует, неверен или принадлежит другой сессии, возвращать `403 Forbidden` и оставлять email прежним.
- Дополнительно задать сессионной cookie атрибут `SameSite=Lax` или `Strict`, если это совместимо со сценариями входа.

### 6. Takeaways (Выводы)
Отсутствие токена CSRF даёт повод для проверки.

## Lab 2: CSRF where token validation depends on request method
## Lab 3: CSRF where token validation depends on token being present
## Lab 4: CSRF where token is not tied to user session
## Lab 5: CSRF where token is tied to non-session cookie
## Lab 6: CSRF where token is duplicated in cookie
## Lab 7: SameSite Lax bypass via method override
## Lab 8: SameSite Strict bypass via client-side redirect
## Lab 9: SameSite Strict bypass via sibling domain
## Lab 10: CSRF where Referer validation depends on header being present
## Lab 11: CSRF with broken Referer validation
