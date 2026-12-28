# Access control vulnerabilities

## Оглавление

1. [Unprotected admin functionality](#lab-1-unprotected-admin-functionality)
2. [Unprotected admin functionality with unpredictable URL](#lab-2-unprotected-admin-functionality-with-unpredictable-url)
3. [User role controlled by request parameter](#lab-3-user-role-controlled-by-request-parameter)
4. [User role can be modified in user profile](#lab-4-user-role-can-be-modified-in-user-profile)
5. [URL-based access control can be circumvented](#lab-5-url-based-access-control-can-be-circumvented)
6. [Method-based access control can be circumvented](#lab-6-method-based-access-control-can-be-circumvented)
7. [User ID controlled by request parameter](#lab-7-user-id-controlled-by-request-parameter)
8. [User ID controlled by request parameter, with unpredictable user IDs](#lab-8-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)
9. [User ID controlled by request parameter with data leakage in redirect](#lab-9-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)
10. [User ID controlled by request parameter with password disclosure](#lab-10-user-id-controlled-by-request-parameter-with-password-disclosure)
11. [Insecure direct object references](#lab-11-insecure-direct-object-references)
12. [Multi-step process with no access control on one step](#lab-12-multi-step-process-with-no-access-control-on-one-step)
13. [Referer-based access control](#lab-13-referer-based-access-control)

## Lab 1: Unprotected admin functionality
https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality

### 1. Что это за проблема
Приложение позволяет пользователю без прав администратора выполнять административные действия. Это нарушение вертикального контроля доступа — пользователь получает возможности более привилегированной роли.

### 2. Root Cause (Почему приложение это допустило)
Сервер не проверяет, есть ли у пользователя право выполнять запрошенную административную операцию. Отсутствие ссылки на панель в интерфейсе ограничивает её видимость, но не запрещает серверу выполнить действие.

### 3. Impact (Что получает атакующий и что это значит для бизнеса)
Если сервер также не проверяет права при удалении учётных записей, пользователь без административных прав может удалить чужую учётную запись. Владелец потеряет доступ к сервису, а службе поддержки придётся разбирать инцидент и восстанавливать доступ.

### 4. Как обнаружил
В файле `robots.txt` в директиве `Disallow` я заметил путь к административной панели. Панель открылась без прав администратора. Эти наблюдения подтверждают доступ к панели. Результат удаления учётной записи не зафиксирован.

### 5. Remediation (Меры по устранению уязвимости)
- На сервере проверять права при каждом обращении к панели и отдельно перед выполнением каждой административной операции.
- Определять права по данным текущего пользователя на сервере. Если разрешение не выдано явно, запрещать операцию.
- Добавить автоматические тесты для гостя, обычного пользователя и администратора. Для первых двух случаев проверять и отказ в доступе, и сохранность учётной записи.

### 6. Takeaways (Выводы)
Доступ к странице и право выполнить действие — две отдельные проверки. Даже если панель закрыта для обычных пользователей, обработчик удаления должен самостоятельно проверять полномочия.

## Lab 2: Unprotected admin functionality with unpredictable URL
https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url

### 1. Что это за проблема
Пользователь без прав администратора может открыть административную панель, если знает её адрес. Это нарушение вертикального контроля доступа.

### 2. Root Cause (Почему приложение это допустило)
Сервер принимает знание непредсказуемого URL за подтверждение полномочий. Он возвращает содержимое панели без проверки того, разрешён ли текущему пользователю доступ к ней. Такой подход называют защитой за счёт сокрытия (Security through obscurity).

### 3. Impact (Что получает атакующий и что это значит для бизнеса)
В лабораторной пользователь без прав администратора смог удалить чужую учётную запись. В реальном сервисе это привело бы к потере доступа для владельца записи.

### 4. Как обнаружил
В исходном коде главной страницы я заметил, что клиентский JavaScript содержит URL административной панели. Без прав администратора мне удалось открыть панель и удалить тестовую учётную запись `carlos`.

### 5. Remediation (Меры по устранению уязвимости)
- Проверять на сервере право пользователя на просмотр панели до возврата её содержимого.
- Отдельно проверять полномочия на каждую административную операцию до изменения данных. При отсутствии разрешения отклонять запрос.
- Добавить автоматические тесты для случая, когда адрес панели уже известен. Гость и обычный пользователь не должны получать содержимое панели или изменять учётные записи через административные функции.

### 6. Takeaways (Выводы)
В отличие от первой лабораторной, здесь URL сложно угадать. Требование к защите остаётся прежним — даже если адрес панели станет общедоступным, выполнять административные действия смогут только пользователи с соответствующими правами.

## Lab 3: User role controlled by request parameter

## Lab 4: User role can be modified in user profile

## Lab 5: URL-based access control can be circumvented

## Lab 6: Method-based access control can be circumvented

## Lab 7: User ID controlled by request parameter

## Lab 8: User ID controlled by request parameter, with unpredictable user IDs

## Lab 9: User ID controlled by request parameter with data leakage in redirect

## Lab 10: User ID controlled by request parameter with password disclosure

## Lab 11: Insecure direct object references

## Lab 12: Multi-step process with no access control on one step

## Lab 13: Referer-based access control
