# Cross-site scripting

## Оглавление

1. [Reflected XSS into HTML context with nothing encoded](#lab-1-reflected-xss-into-html-context-with-nothing-encoded)
2. [Stored XSS in HTML](#lab-2-stored-xss-in-html)
3. [DOM XSS in document.write](#lab-3-dom-xss-in-documentwrite)
4. [DOM XSS in innerHTML](#lab-4-dom-xss-in-innerhtml)
5. [DOM XSS in jQuery href handling](#lab-5-dom-xss-in-jquery-href-handling)
6. [DOM XSS in jQuery selector handling](#lab-6-dom-xss-in-jquery-selector-handling)
7. [Reflected XSS in an HTML attribute](#lab-7-reflected-xss-in-an-html-attribute)
8. [Stored XSS in a link attribute](#lab-8-stored-xss-in-a-link-attribute)
9. [Reflected XSS in a JavaScript string](#lab-9-reflected-xss-in-a-javascript-string)
10. [DOM XSS in a select element](#lab-10-dom-xss-in-a-select-element)
11. [DOM XSS in AngularJS expressions](#lab-11-dom-xss-in-angularjs-expressions)
12. [Reflected DOM XSS](#lab-12-reflected-dom-xss)
13. [Stored DOM XSS](#lab-13-stored-dom-xss)
14. [Reflected XSS with restricted tags and attributes](#lab-14-reflected-xss-with-restricted-tags-and-attributes)
15. [Reflected XSS with custom elements](#lab-15-reflected-xss-with-custom-elements)
16. [Reflected XSS in SVG](#lab-16-reflected-xss-in-svg)
17. [Reflected XSS in a canonical link](#lab-17-reflected-xss-in-a-canonical-link)
18. [Reflected XSS in JavaScript with escaped quotes](#lab-18-reflected-xss-in-javascript-with-escaped-quotes)
19. [Reflected XSS in JavaScript with HTML encoding](#lab-19-reflected-xss-in-javascript-with-html-encoding)
20. [Stored XSS in an onclick handler](#lab-20-stored-xss-in-an-onclick-handler)
21. [Reflected XSS in a template literal](#lab-21-reflected-xss-in-a-template-literal)
22. [Reflected XSS with AngularJS sandbox restrictions](#lab-22-reflected-xss-with-angularjs-sandbox-restrictions)
23. [Reflected XSS with AngularJS and CSP](#lab-23-reflected-xss-with-angularjs-and-csp)
24. [Reflected XSS with restricted event handlers](#lab-24-reflected-xss-with-restricted-event-handlers)
25. [Reflected XSS in a JavaScript URL](#lab-25-reflected-xss-in-a-javascript-url)
26. [XSS and cookie confidentiality](#lab-26-xss-and-cookie-confidentiality)
27. [XSS and password confidentiality](#lab-27-xss-and-password-confidentiality)
28. [XSS and CSRF protection](#lab-28-xss-and-csrf-protection)
29. [Reflected XSS with CSP and dangling markup](#lab-29-reflected-xss-with-csp-and-dangling-markup)
30. [Reflected XSS and CSP policy configuration](#lab-30-reflected-xss-and-csp-policy-configuration)

## Lab 1: Reflected XSS into HTML context with nothing encoded
https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded

### 1. Что это за проблема
Приложение выводит поисковый запрос на странице результатов без HTML-кодирования. Браузер может воспринять часть запроса как разметку и выполнить JavaScript в контексте сайта. Это отражённый межсайтовый скриптинг (Reflected XSS).

### 2. Root Cause (Почему приложение это допустило)
При формировании HTML-ответа сервер вставляет поисковую строку прямо в текст страницы. Символы вроде `<` и `>` сохраняют своё специальное значение для HTML-парсера. В результате пользовательский ввод может изменить структуру документа.

### 3. Impact (Что получает атакующий и что это значит для бизнеса)
Если в браузере пользователя выполнится посторонний скрипт, он сможет читать данные на странице и менять её содержимое. Например, в личном кабинете это может привести к раскрытию персональных данных. Масштаб последствий зависит от того, какие данные и функции доступны пользователю на сайте.

### 4. Как обнаружил
Я ввёл в поле поиска тестовую строку с тегом `script` и нажал «Search».

### 5. Remediation (Меры по устранению уязвимости)
- Выводить поисковую строку через шаблонизатор с включённым автоматическим HTML-экранированием. Для этого значения не использовать режим вывода необработанного HTML.
- Добавить регрессионный тест со строкой `A < B & C > D`. Проверить, что текст отображается без искажений. Отдельно проверить, что строка с HTML-тегами остаётся текстом и не создаёт новых элементов в DOM.

### 6. Takeaways (Выводы)
Для каждого поля ввода нужно проверять, правильно ли приложение экранирует пользовательские данные во всех местах, где их выводит. Например, на странице результатов поиска браузер должен отображать введённые HTML-теги как обычный текст.

## Lab 2: Stored XSS in HTML

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 3: DOM XSS in document.write

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 4: DOM XSS in innerHTML

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 5: DOM XSS in jQuery href handling

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 6: DOM XSS in jQuery selector handling

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 7: Reflected XSS in an HTML attribute

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 8: Stored XSS in a link attribute

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 9: Reflected XSS in a JavaScript string

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 10: DOM XSS in a select element

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 11: DOM XSS in AngularJS expressions

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 12: Reflected DOM XSS

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 13: Stored DOM XSS

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 14: Reflected XSS with restricted tags and attributes

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 15: Reflected XSS with custom elements

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 16: Reflected XSS in SVG

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 17: Reflected XSS in a canonical link

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 18: Reflected XSS in JavaScript with escaped quotes

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 19: Reflected XSS in JavaScript with HTML encoding

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 20: Stored XSS in an onclick handler

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 21: Reflected XSS in a template literal

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 22: Reflected XSS with AngularJS sandbox restrictions

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 23: Reflected XSS with AngularJS and CSP

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 24: Reflected XSS with restricted event handlers

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 25: Reflected XSS in a JavaScript URL

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 26: XSS and cookie confidentiality

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 27: XSS and password confidentiality

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 28: XSS and CSRF protection

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 29: Reflected XSS with CSP and dangling markup

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)

## Lab 30: Reflected XSS and CSP policy configuration

### 1. Что это за проблема

### 2. Root Cause (Почему приложение это допустило)

### 3. Impact (Что получает атакующий и что это значит для бизнеса)

### 4. Как обнаружил

### 5. Remediation (Меры по устранению уязвимости)

### 6. Takeaways (Выводы)
