# Архитектура Центрального Хаба mmHome (Orange Pi Zero 3)

```mermaid
flowchart TB
    subgraph Internet [Внешняя сеть]
        Router[Домашний Wi-Fi роутер]
        TG[Telegram Bot API]
    end

    subgraph Hub [Orange Pi Zero 3 — Центральный Хаб]
        direction TB
        
        subgraph Net [Сетевой слой Linux]
            STA[Wi-Fi Клиент STA / USB-адаптер<br/>Выход в интернет]
            AP[Точка доступа AP: mmHome_IoT<br/>Статический IP: 192.168.4.1]
        end

        MQTT[MQTT-брокер Mosquitto<br/>Порт 1883]

        subgraph PythonApp [Программное ядро на Python]
            Core[Движок сценариев и маршрутизации<br/>asyncio + aiomqtt]
            Reg[Модуль регистрации устройств<br/>Provisioning]
            DB[(SQLite БД:<br/>Реестр устройств и статусы)]
            BLE[Модуль авто-сопряжения<br/>Acoustic + BLE bleak]
            Bot[Telegram-бот aiomqtt + aiogram 3<br/>Этап 4]
        end

        STA <--> Router
        AP <--> MQTT
        MQTT <--> Core
        Core <--> Reg
        Reg <--> DB
        BLE -.->|Передача SSID/пароля| MQTT
        Bot <--> MQTT
        Bot <--> STA
    end

    subgraph IoT [Локальная подсеть умного дома 192.168.4.x]
        Speaker[Умная колонка ESP32-S3]
        LED[Светодиодная лента]
        Sensors[Датчики: дверь, движение]
    end

    AP <-->|Wi-Fi mmHome_IoT| Speaker
    AP <-->|Wi-Fi mmHome_IoT| LED
    AP <-->|Wi-Fi mmHome_IoT| Sensors
    Router <--> TG
```
