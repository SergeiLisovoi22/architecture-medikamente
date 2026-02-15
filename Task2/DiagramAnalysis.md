1) Новые блоки в целевой архитектуре для Privacy by Design
   A. Единый контур идентификации и доступа

1. Identity Provider (IdP)

    -SSO, OAuth2/OIDC, MFA

2. Policy Decision Point (PDP) / Policy Engine

    -централизованные политики доступа (ABAC): patient_id, doctor_id, branch_id, consent, data_tag

3. API Gateway

    -единая точка входа, TLS, rate limiting, WAF, проверка токенов, фильтрация полей по тегам

4. Fine-grained Authorization (FGA) слой

    -проверка прав на уровне “объект+действие” (например: “пациент может читать только свои анализы”)

B. Управление приватностью как продуктовая функция

5. Consent and Preference Service

    -согласия на обработку, каналы уведомлений, запрет обработки по запросу

6. Data Subject Request (DSR) Service

    -запрос на удаление/ограничение обработки/выгрузку данных (для требований Privacy и внутреннего контроля)

C. Управление данными и предотвращение утечек

7. Data Classification and Tagging Service

    -единая схема тегов: PII, MEDICAL, FINANCE, INTERNAL, ANONYMIZED, AUDIT

8. DLP правила на периметре (минимально: на API Gateway и интеграциях)

    -блок/алерт при попытке выгрузки чувствительных данных не по контракту

9. Audit Log + Security Analytics

    -неизменяемые логи доступа, корреляция событий, алерты на аномалии (массовые чтения/экспорт)

D. Шифрование и секреты

10. KMS / Key Management + Vault

    -ключи, ротации, секреты, подключения

11. Encryption at rest + TLS everywhere + mTLS для внешних интеграций

    -особенно для лаборатории

E. Privacy в SDLC

12. CI/CD Privacy Checks

    -автоматический контроль: “сервис обращается к MEDICAL без политики/без аудита” → блок релиза

13. Data Lineage / Catalog

    -lineage для потоков, понимание источников, трассировка утечек (можно через NiFi provenance + каталог метаданных)

2) Аналитический слой с учётом Privacy by Design

Цель: дать BI/ML/AI, не раздавая сырые PII/MEDICAL.

Рекомендуемый слой аналитики

1. Ingestion and Transformation (Apache NiFi)

    -загрузка данных из Core, из 1С, из файлов в период миграции

    -обезличивание/псевдонимизация по правилам

    -присвоение тегов и контроль контрактов

2. Data Lakehouse (Analytics Storage)

    -хранит только ANONYMIZED наборы (или сильно ограниченные “security enclave” витрины)

3. Semantic Layer / BI Layer

    -готовые витрины (например: выручка, загрузка врачей, LTV, повторные визиты)

4. Privacy Guardrails

    -запрет join-ов, которые могут реидентифицировать

    -контроль k-anonymity (простое правило) или дифференциальная приватность (по желанию как “advanced”)

5. Access

    -аналитики получают доступ только к ANONYMIZED

    -любые исключения — через “break-glass” процесс с аудитом

3) C4 диаграмма контекста целевого состояния

Это C4 Context (уровень System Context): показывает систему “Medicamente Digital Platform” и внешние акторы/системы.

flowchart LR
%% Actors
Patient["Пациент"]
Doctor["Врач"]
Reception["Ресепшен"]
Cashier["Кассир"]
Accountant["Бухгалтер"]
Warehouse["Склад"]
IT["IT администратор"]

%% External systems
Lab["Лаборатория API"]
OneCAcc["1C Бухгалтерия"]
OneCStock["1C Торговля и склад"]
KKM["ККМ Эквайринг"]
Notify["Сервис уведомлений SMS Push Voice"]
Reg["Регулятор и аудит"]

%% System under design
subgraph Medicamente["Medicamente Digital Platform"]
Portal["Портал и мобильное приложение"]
Staff["Портал сотрудников"]
Core["Core CRM Appointments Medical"]
Billing["Billing and Payments"]
Integr["Integration and Data Flow NiFi"]
Privacy["Privacy Layer IdP Policy Consent Audit"]
Analytics["Analytics Platform Lakehouse BI"]
end

%% Flows
Patient --> Portal
Doctor --> Staff
Reception --> Staff
Cashier --> Staff
Accountant --> Staff
Warehouse --> Staff
IT --> Privacy

Portal --> Privacy
Staff --> Privacy
Privacy --> Core
Privacy --> Billing

Core --> Integr
Integr --> Lab
Billing --> KKM
Billing --> OneCAcc
Core --> OneCStock

Core --> Notify
Billing --> Notify

Core --> Analytics
Billing --> Analytics
Integr --> Analytics

Privacy --> Reg

- Все каналы (портал/мобилка/портал сотрудников) ходят только через Privacy Layer (IdP+Policy+Consent+Audit).

- Аналитика питается данными через Integration/Data Flow слой, где выполняются tagging + обезличивание, и в Analytics попадает преимущественно ANONYMIZED.