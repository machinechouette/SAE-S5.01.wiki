```mermaid
flowchart LR
    subgraph Pi["Raspberry Pi 3 (cyberdeck)"]
        FE["Frontend React<br/>(Chromium kiosque)"]
        BE["Backend FastAPI<br/>moteur de jeu"]
        MQ["Mosquitto (MQTT)"]
        DB[("SQLite")]
        USB["Clés USB<br/>(module 3)"]
    end
    Carte["Arduino / ESP32<br/>balance, LED"] -- "Wi-Fi / MQTT" --> MQ
    MQ <--> BE
    BE <--> DB
    USB --> BE
    FE <-- "REST /api + WebSocket /ws" --> BE
    Manette["Manette Xbox 360"] -- "USB (API Gamepad)" --> FE
```