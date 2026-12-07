# Autoheater

**Autoheater** is a mobile control and monitoring project for compatible autonomous air heaters. It combines an ESP32-C3-based controller with an Android application, providing a clearer way to operate the heater and observe its current status.

This repository is the **public project page and release channel**. It contains project information and, when published, downloadable application and firmware releases. It does not contain the implementation source code.

[Русская версия](#русская-версия)

## What the project is for

The project aims to make day-to-day heater operation more convenient:

- control the heater from an Android phone;
- view current operating information and telemetry;
- see the installed Android app version and the firmware version reported by the controller;
- receive application and controller updates through published releases as the update system becomes available.

The controller is based on **ESP32-C3** hardware. The phone and controller communicate over a network connection. This page intentionally describes the system only at a product level; low-level protocols, implementation details, wiring logic, credentials and internal control algorithms are not published here.

## Project components

| Component | Purpose |
|---|---|
| Android application | User interface for heater control, status and settings |
| ESP32-C3 controller | Interface between the heater and the mobile application |
| Release packages | Published Android application and controller firmware builds |

## Downloads

Published files will appear on the [Releases](https://github.com/dsr987/autoheater/releases) page.

A release may include:

- **Android APK** — application package for manual installation;
- **ESP32-C3 firmware (.bin)** — controller firmware image;
- **SHA-256 checksum** — to verify that a downloaded file matches the published release;
- **release notes** — version information and a summary of user-visible changes.

Only use files published in this repository's Releases section. Do not install artifacts from untrusted mirrors.

> Releases and automatic update delivery are being prepared. Until a package is published here, there is no public download available from this repository.

## Update approach

The intended update flow is designed to keep the two software components identifiable:

1. The Android application displays its own installed version.
2. The application can display the controller firmware version when the controller reports it.
3. Published releases provide versioned packages and checksums.
4. Firmware transfer and installation are performed only through the supported update process.

The exact availability of update functions depends on the application and firmware version. Release notes will identify any limitations.

## Compatibility

- Controller target: **ESP32-C3**.
- Mobile platform: **Android**.
- Heater compatibility depends on the controller hardware revision and the tested heater configuration. Check the release notes before updating or connecting hardware.

Do not assume that a firmware image is compatible with a different ESP32 family or an unrelated heater model.

## Safety

Autoheater is an independent development project and is not affiliated with heater manufacturers.

A software controller must not be treated as a replacement for the heater's built-in protections or for correct installation. Incorrect wiring, unsuitable power supplies or unsupported hardware can cause equipment damage or unsafe operation.

- Follow the heater manufacturer's installation and safety requirements.
- Disconnect power before changing wiring.
- Do not connect hardware configurations that are not documented for the specific controller revision.
- Monitor initial tests and verify that the heater's original safety functions remain operational.
- Do not update the controller while heater operation or power stability could be affected.

Use the project at your own risk.

## Privacy and connectivity

The application is intended to communicate with the controller over the configured network. Do not expose the controller or its management interface directly to the public Internet. Use a trusted network and protect access to your devices.

No account, cloud service or remote-access feature should be assumed unless it is explicitly described in the documentation for a particular release.

## Reporting issues

For a useful bug report, include:

- Android device model and Android version;
- application version;
- controller firmware version, if visible;
- a short description of the observed behavior;
- relevant screenshots or logs with passwords, tokens, addresses and other private data removed.

Do not publish personal information, network credentials, device passwords or private implementation details in public issues.

---

## Русская версия

**Autoheater** — проект управления и мониторинга совместимого автономного воздушного отопителя через Android-приложение и контроллер на базе ESP32-C3.

Этот репозиторий предназначен для публичной информации о проекте и распространения готовых версий. Исходный код и внутренние детали реализации здесь не публикуются.

### Для чего нужен проект

- управление отопителем со смартфона;
- просмотр текущего состояния и телеметрии;
- отображение версии установленного Android-приложения и версии прошивки контроллера;
- получение обновлений приложения и контроллера через опубликованные релизы по мере готовности системы обновлений.

### Из чего состоит система

| Компонент | Назначение |
|---|---|
| Android-приложение | Интерфейс управления, состояния и настроек |
| Контроллер ESP32-C3 | Связь между отопителем и мобильным приложением |
| Пакеты релизов | Готовые версии приложения и прошивки |

На этой странице намеренно не раскрываются низкоуровневые протоколы, алгоритмы управления, схемы реализации, параметры доступа и другие внутренние технические детали.

### Загрузки и обновления

Готовые файлы будут публиковаться на странице [Releases](https://github.com/dsr987/autoheater/releases). В состав релиза могут входить:

- APK-файл Android-приложения;
- BIN-файл прошивки ESP32-C3;
- контрольная сумма SHA-256;
- описание изменений и ограничений версии.

На данный момент публичные пакеты в этом репозитории ещё не опубликованы. Используйте только файлы из раздела Releases, не скачивайте прошивки из неизвестных источников.

### Совместимость

- контроллер: **ESP32-C3**;
- мобильное приложение: **Android**;
- совместимость с конкретным отопителем зависит от аппаратной версии контроллера и проверенной конфигурации.

Не устанавливайте прошивку для другой модели ESP32 или неподтверждённой конфигурации отопителя.

### Безопасность

Autoheater — независимый проект, не связанный с производителями отопителей. Он не заменяет штатные системы защиты отопителя и не отменяет требований производителя к монтажу и эксплуатации.

Перед изменением подключения отключайте питание. Первые испытания проводите под наблюдением и убедитесь, что штатные защитные функции отопителя сохранены. Не используйте неподтверждённые аппаратные конфигурации и не обновляйте контроллер в условиях нестабильного питания.

Использование проекта осуществляется на ваш риск.

### Конфиденциальность и сеть

Приложение предназначено для связи с контроллером через настроенную сеть. Не открывайте интерфейс контроллера напрямую в публичный Интернет. Используйте доверенную сеть и защищайте доступ к устройствам.

Не публикуйте в открытых обсуждениях пароли, токены, адреса доступа, персональные данные и диагностические журналы без предварительного удаления конфиденциальной информации.

### Сообщения об ошибках

При описании проблемы укажите модель телефона, версию Android, версию приложения, версию прошивки контроллера (если отображается) и краткое описание проблемы. Скриншоты и журналы перед публикацией очистите от паролей и других секретных данных.
