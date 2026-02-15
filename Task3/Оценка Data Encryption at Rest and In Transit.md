1. Классификация данных

Сначала определяем что защищаем — без этого нельзя выбрать шифрование.

Классы данных в системе
Класс данных	                            Примеры	                            Чувствительность	Риск при утечке
Персональные данные (PII)	                ФИО, телефон, email, дата рождения	Высокая	            Нарушение 152-ФЗ, штрафы, потеря доверия
Медицинская тайна	                        диагнозы, анализы, назначения	    Критическая	        Юридическая ответственность, репутационный ущерб
Финансовые данные	                        платежи, чеки, транзакции	        Высокая	            мошенничество, финансовые потери
Аутентификационные данные	                логины, токены, роли	            Критическая	        компрометация всей системы
Аналитические данные (анонимизированные)	агрегированная статистика	        Средняя	            повторная идентификация
Системные логи и аудит	                    события доступа	                    Средняя	            сокрытие атак

2. Классификация по состояниям данных

Теперь ключевая часть задания.

Состояние данных	    Где возникает
Data at Rest	        базы данных, Data Lake, файловые хранилища
Data in Transit	        API, интеграции, NiFi, лаборатория
Data in Use	            обработка внутри сервисов

3. Таблица защиты (как в примере)
   🔐 Основной реестр защиты данных
   Данные	                        В чём необходимость защиты	                    Инструменты защиты
   Персональные данные (PII Store)	Требования 152-ФЗ, риск идентификации личности	AES-256 encryption at rest, TLS 1.3, RBAC/ABAC, tokenization
   Медицинские записи	            Медицинская тайна, высокий регуляторный риск	Transparent DB Encryption (TDE), field-level encryption, mTLS
   Финансовые данные	            Финансовое мошенничество	                    PCI-DSS подходы, encryption at rest, secure key storage
   Данные аутентификации	        Захват аккаунтов	                            bcrypt/argon2 hashing, secrets vault
   Интеграционные потоки (NiFi)	    Перехват данных при передаче	                TLS 1.3, mTLS, API Gateway validation
   Лабораторные результаты	        Передача внешним системам	                    contract-based API + TLS + data minimization
   Analytics Data Lake	            риск deanonymization	                        anonymization, masking, pseudonymization
   Audit Log	                    сокрытие следов атак	                        WORM storage, immutable logs, signing

4. Encryption at Rest (шифрование при хранении)
   Что внедряется
✅ Database Encryption

    AES-256

    Transparent Data Encryption (PostgreSQL / storage level)

✅ Field-level encryption

Для:

- паспортных данных

- контактов

- медицинских диагнозов

✅ Disk encryption

- LUKS / BitLocker / Cloud KMS disks

- серверы и backup storage

Где применяется в архитектуре
Компонент	            Метод
PII Store	            AES-256 + field encryption
Medical Records Store	TDE + column encryption
Payments Store	        encrypted volumes
Data Lake	            anonymized datasets + encryption
Audit Log	            immutable encrypted storage

5. Encryption in Transit (шифрование при передаче)
   Обязательные механизмы
   TLS 1.3

Для:

- портал ↔ backend

- mobile app ↔ API

- внутренние сервисы

mTLS (mutual TLS)

Для:

- Apache NiFi ↔ лаборатория

- межсервисные соединения

API Gateway protection

- certificate validation

- schema validation

- rate limiting

Потоки из твоей диаграммы
Поток	                Защита
Portal → Core	        HTTPS TLS 1.3
Core → NiFi	            mTLS
NiFi → Laboratory	    mTLS + contracts
1C → Core	            TLS VPN tunnel
Analytics ingestion	    encrypted pipelines

6. Автоматизированный контроль защиты

Это отдельное требование задания.

Реализуем:
Data Lineage

- Apache NiFi provenance tracking

- отслеживание происхождения данных

Policy Enforcement

- автоматическая проверка тегов данных

- запрет передачи PII без masking

Continuous Monitoring

- SIEM интеграция

- аномалии доступа

7. Средства контроля за данными
   Средство	                                Назначение
   Apache NiFi	                            контроль потоков данных
   API Gateway	                            контроль доступа
   IAM / IdP	                                управление ролями
   Audit Log	                                отслеживание действий
   DLP policies	                            предотвращение утечек
   Monitoring (Prometheus/VictoriaMetrics)	обнаружение аномалий
  
8. Реестр программных и аппаратных средств защиты

    Программные:

    TLS 1.3 / mTLS
    
    PostgreSQL TDE
    
    Hashicorp Vault / KMS
    
    Apache NiFi
    
    API Gateway
    
    SIEM система
    
    RBAC/ABAC IAM

    Аппаратные:

    TPM / HSM (хранение ключей)
    
    encrypted disks
    
    защищённые серверы AD

✅ Итоговое обоснование

В системе реализована многоуровневая стратегия защиты данных, учитывающая их состояние (at rest и in transit),
чувствительность и профиль риска. Персональные, медицинские и финансовые данные изолированы 
в отдельных хранилищах и защищены криптографическими механизмами AES-256 и TLS 1.3. 
Передача данных осуществляется через контролируемые интеграционные каналы с использованием mTLS. 
Автоматизированный контроль обеспечивается механизмами Data Lineage, аудитом доступа 
и централизованным журналированием событий безопасности.