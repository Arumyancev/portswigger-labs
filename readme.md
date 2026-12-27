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
