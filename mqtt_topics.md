# Карта MQTT-топиков проекта mmHome (API-контракт v2.0)

**Базовый префикс проекта:** `mmhome/`  
**Формат полезных данных (Payload):** JSON-строки.

---

## 1. Системные топики Хаба (Orange Pi Zero 3)

| Топик | Направление | Пример Payload | Описание |
| :--- | :--- | :--- | :--- |
| `mmhome/hub/status` | Хаб → Все | `{"status": "online", "uptime": 3600}` | Статус работоспособности центрального хаба (`retain = true`) |
| `mmhome/hub/register` | Устройство → Хаб | `{"device_id": "led_01", "type": "led_strip", "fw": "1.0"}` | Регистрация нового устройства в реестре хаба |
| `mmhome/hub/scenarios/set` | Бот → Хаб | `{"name": "Приветствие", "trigger": {...}, "actions": [...]}` | Добавление или обновление пользовательского сценария («Если — То») |
| `mmhome/hub/pairing/cmd` | Бот → Хаб | `{"action": "start", "timeout": 60}` | Запуск или отмена (`stop`) режима сопряжения устройств |
| `mmhome/hub/pairing/state` | Хаб → Бот | `{"state": "success", "device_id": "led_01"}` | Статус процесса сопряжения (`scanning`, `success`, `timeout`) |

---

## 2. Исполнительные устройства (паттерн `desired` / `state`)

*Принцип работы:* Хаб публикует целевые параметры в топик **`desired`**. Устройство считывает их, применяет у себя и подтверждает изменение публикацией в топик **`state`**.

| Топик | Направление | Пример Payload | Описание |
| :--- | :--- | :--- | :--- |
| `mmhome/devices/<device_id>/desired` | Хаб → Устройство | `{"power": "ON", "brightness": 80, "color": "#FF5500"}` | Желаемое состояние устройства (например, `mmhome/devices/led_01/desired`) |
| `mmhome/devices/<device_id>/state` | Устройство → Хаб | `{"power": "ON", "brightness": 80, "color": "#FF5500"}` | Фактическое текущее состояние устройства (`retain = true`) |

---

## 3. Периферийные датчики

*Принцип работы:* Датчик только обновляет свой топик состояния. Хаб слушает изменения и запускает привязанные к ним пользовательские сценарии.

| Топик | Направление | Пример Payload | Описание |
| :--- | :--- | :--- | :--- |
| `mmhome/sensors/<sensor_id>/state` | Датчик → Хаб | `{"state": "OPEN", "battery": 95}` | Состояние датчика двери (`mmhome/sensors/door_01/state`) |
| `mmhome/sensors/<sensor_id>/state` | Датчик → Хаб | `{"detected": true, "battery": 88}` | Состояние датчика движения (`mmhome/sensors/motion_01/state`) |

---

## 4. Умная колонка (ESP32-S3)

| Топик | Направление | Пример Payload | Описание |
| :--- | :--- | :--- | :--- |
| `mmhome/speaker/cmd` | Хаб → Колонка | `{"action": "say", "params": {"text": "Привет!"}}` | Единый командный топик (`say`, `set_volume`, `play`, `stop`) |
| `mmhome/speaker/state` | Колонка → Хаб | `{"volume": 50, "muted": false, "playing": false}` | Текущее состояние колонки (`retain = true`) |
| `mmhome/speaker/voice_cmd` | Колонка → Хаб | `{"intent": "led_on", "raw_text": "включи свет"}` | Распознанная голосовая команда для обработки на хабе |
