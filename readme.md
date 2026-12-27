# PortSwigger Web Security Academy

Разборы лабораторных работ [PortSwigger Web Security Academy](https://portswigger.net/web-security). В каждом отчёте описываю, как обнаружил уязвимость, почему она возникла, к чему может привести и как её устранить.

## Оглавление

1. [CSRF — подделка межсайтовых запросов](./01-csrf.md)
   - [Lab 1. CSRF vulnerability with no defenses](./01-csrf.md#lab-1-csrf-vulnerability-with-no-defenses)
   - [Lab 2. CSRF where token validation depends on request method](./01-csrf.md#lab-2-csrf-where-token-validation-depends-on-request-method)
   - [Lab 3. CSRF where token validation depends on token being present](./01-csrf.md#lab-3-csrf-where-token-validation-depends-on-token-being-present)
   - [Lab 4. CSRF where token is not tied to user session](./01-csrf.md#lab-4-csrf-where-token-is-not-tied-to-user-session)
   - [Lab 5. CSRF where token is tied to non-session cookie](./01-csrf.md#lab-5-csrf-where-token-is-tied-to-non-session-cookie)
   - [Lab 6. CSRF where token is duplicated in cookie](./01-csrf.md#lab-6-csrf-where-token-is-duplicated-in-cookie)
   - [Lab 7. SameSite Lax bypass via method override](./01-csrf.md#lab-7-samesite-lax-bypass-via-method-override)
   - [Lab 8. SameSite Strict bypass via client-side redirect](./01-csrf.md#lab-8-samesite-strict-bypass-via-client-side-redirect)
2. [Access Control — уязвимости контроля доступа](./02-access-control-vulnerabilities.md)
   - [Lab 1. Unprotected admin functionality](./02-access-control-vulnerabilities.md#lab-1-unprotected-admin-functionality)
   - [Lab 2. Unprotected admin functionality with unpredictable URL](./02-access-control-vulnerabilities.md#lab-2-unprotected-admin-functionality-with-unpredictable-url)
   - [Lab 3. User role controlled by request parameter](./02-access-control-vulnerabilities.md#lab-3-user-role-controlled-by-request-parameter)
   - [Lab 4. User role can be modified in user profile](./02-access-control-vulnerabilities.md#lab-4-user-role-can-be-modified-in-user-profile)
   - [Lab 5. URL-based access control can be circumvented](./02-access-control-vulnerabilities.md#lab-5-url-based-access-control-can-be-circumvented)
   - [Lab 6. Method-based access control can be circumvented](./02-access-control-vulnerabilities.md#lab-6-method-based-access-control-can-be-circumvented)
   - [Lab 7. User ID controlled by request parameter](./02-access-control-vulnerabilities.md#lab-7-user-id-controlled-by-request-parameter)
   - [Lab 8. User ID controlled by request parameter, with unpredictable user IDs](./02-access-control-vulnerabilities.md#lab-8-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)
   - [Lab 9. User ID controlled by request parameter with data leakage in redirect](./02-access-control-vulnerabilities.md#lab-9-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)
   - [Lab 10. User ID controlled by request parameter with password disclosure](./02-access-control-vulnerabilities.md#lab-10-user-id-controlled-by-request-parameter-with-password-disclosure)
   - [Lab 11. Insecure direct object references](./02-access-control-vulnerabilities.md#lab-11-insecure-direct-object-references)
   - [Lab 12. Multi-step process with no access control on one step](./02-access-control-vulnerabilities.md#lab-12-multi-step-process-with-no-access-control-on-one-step)
   - [Lab 13. Referer-based access control](./02-access-control-vulnerabilities.md#lab-13-referer-based-access-control)
