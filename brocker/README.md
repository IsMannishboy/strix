# MQTT Broker (Mosquitto) для Home Assistant — arm64

Docker-образ MQTT-брокера на базі Eclipse Mosquitto, зібраний під архітектуру
**arm64** (Raspberry Pi та подібні пристрої), з увімкненою аутентифікацією
та WebSocket-листенером — готовий до підключення в Home Assistant.

## Структура файлів

```
brocker/
├── Dockerfile        # інструкція збірки образу
├── mosquitto.conf     # конфіг брокера
├── passwd              # файл з хешами логінів/паролів (не plaintext)
└── README.md           # цей файл
```




## 3. Покрокова інструкція — що саме було виконано

### Крок 1. Перевірка Docker та buildx

```bash
which docker && docker --version
docker buildx version
```



### Крок 3. Налаштування збірки під arm64 (QEMU-емуляція)

Хост — amd64, а образ треба зібрати під **arm64**. Дефолтний buildx-білдер (`driver: docker`) вміє збирати тільки під нативну архітектуру хоста, тому:

**3.1. Встановили QEMU binfmt-хендлери** (дозволяють ядру виконувати arm64-бінарники через емуляцію):
```bash
docker run --privileged --rm tonistiigi/binfmt --install arm64
```
`--privileged` потрібен, бо реєстрація binfmt-хендлерів у ядрі хоста — привілейована операція.

**3.2. Створили новий buildx-білдер з драйвером `docker-container`** (на відміну від дефолтного `docker`-драйвера, він вміє мультиплатформні збірки через BuildKit-контейнер):
```bash
docker buildx create --name arm64builder --driver docker-container --use
```

### Крок 4. Збірка образу

```bash
cd brocker
docker buildx build --platform linux/arm64 -t mqtt-broker-ha:arm64 --load .
```

- `--platform linux/arm64` — цільова архітектура (через QEMU з кроку 3.1);
- `-t mqtt-broker-ha:arm64` — тег образу;
- `--load` — завантажити зібраний образ у локальний `docker images` (без цього прапорця мультиплатформна збірка залишається тільки в кеші builder'а і недоступна для `docker run`).



### Крок 6. Тестовий запуск контейнера (під емуляцією)

```bash
docker run -d --name mqtt-test --platform linux/arm64 \
  -p 18830:1883 -p 19010:9001 mqtt-broker-ha:arm64

docker logs mqtt-test
```

### Крок 7. Перевірка автентифікації

**7.1. Публікація з правильним логіном/паролем — має пройти:**
```bash

```
Результат: `CONNACK (0)` — з'єднання прийнято, повідомлення опубліковане.

**7.2. Анонімна публікація без логіна — має бути відхилена:**
```bash
docker run --rm --network host eclipse-mosquitto:2 \
  mosquitto_pub -h 127.0.0.1 -p 18830 -t test/topic -m "hello"
```
Результат: `Connection Refused: not authorised` — саме так і має бути при `allow_anonymous false`.



---

## 4. Як запустити в реальному оточенні

```bash
docker run -d --name mqtt-broker --restart unless-stopped \
  -p 1883:1883 -p 9001:9001 \
  -v mosquitto-data:/mosquitto/data \
  -v mosquitto-log:/mosquitto/log \
  mqtt-broker-ha:arm64
```

---

## 5. Home Assistant — тестовий стенд і перевірка end-to-end

Щоб довести, що брокер реально придатний для роботи з Home Assistant (а не тільки з CLI-клієнтами `mosquitto_pub`/`mosquitto_sub`), поруч був піднятий **справжній** контейнер Home Assistant, підключений до цього брокера, і через нього пройшли дані від імітованого сенсора.

### 5.1. Чому для HA не потрібен окремий Dockerfile

На відміну від брокера, Home Assistant не вимагає кастомної збірки образу:

| | Брокер (Mosquitto) | Home Assistant |
|---|---|---|
| Що "запікається" в образ | Конкретний `mosquitto.conf` + хеш пароля — обов'язково, інакше брокер не стартує коректно | Нічого специфічного — офіційний образ і так очікує всю конфігурацію ззовні, через volume |
| Архітектура | Спеціально зібраний під `arm64` (buildx + QEMU) | Взятий нативний `amd64` — це лише тестовий клієнт для перевірки брокера, під Raspberry Pi він не поїде і в ТЗ не входить |
| Джерело конфігурації | Файли в репозиторії (`mosquitto.conf`, `passwd`) | Runtime state, який HA сам генерує і зберігає у volume після старту |

Офіційний образ `ghcr.io/home-assistant/home-assistant:stable` спроєктований так, щоб уся кастомізація (юзери, інтеграції, паролі) додавалась **після** старту контейнера, через UI/API, а не пересбіркою образу.

### 5.2. Запуск контейнера HA

```bash
docker volume create ha-config

docker run -d --name homeassistant --network host \
  -v ha-config:/config \
  -e TZ=Europe/Kyiv \
  ghcr.io/home-assistant/home-assistant:stable
```

- `--network host` — HA сидить у тій самій мережі, що й хост, тому бачить брокер напряму на `127.0.0.1:1883` без прокидання портів;
- `-v ha-config:/config` — окремий volume, куди HA сам пише всю свою конфігурацію (аналогічно `mosquitto-data`/`mosquitto-log` у брокера) — том створюється порожнім, весь вміст (`configuration.yaml`, БД, `.storage/*`) генерується самим HA при першому старті.

Перевірка готовності:
```bash
curl -s -o /dev/null -w '%{http_code}' http://localhost:8123/
```

### 5.3. Онбординг і підключення до брокера — через REST API

Замість ручного проходження майстра першого запуску в браузері, ці ж кроки виконані через `curl`:

```bash
# 1. Створення адміна — повертає auth_code
curl -X POST http://localhost:8123/api/onboarding/users \
  -d '{"client_id":"http://localhost:8123/","name":"Admin","username":"admin","password":"AdminPass1234!","language":"en"}'

# 2. Обмін auth_code на access_token (Bearer)
curl -X POST http://localhost:8123/auth/token \
  -d "grant_type=authorization_code" -d "code=<auth_code>" -d "client_id=http://localhost:8123/"

# 3. Завершення онбордингу
curl -X POST http://localhost:8123/api/onboarding/core_config -H "Authorization: Bearer $TOKEN"
curl -X POST http://localhost:8123/api/onboarding/analytics   -H "Authorization: Bearer $TOKEN"

# 4. Створення MQTT-інтеграції: відкрити форму
curl -X POST http://localhost:8123/api/config/config_entries/flow \
  -H "Authorization: Bearer $TOKEN" -d '{"handler":"mqtt"}'

# 5. Заповнити форму даними брокера — від імені щойно створеного admin
curl -X POST http://localhost:8123/api/config/config_entries/flow/<flow_id> \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"broker":"127.0.0.1","port":1883,"protocol":"3.1.1","username":"homeassistant","password":"1234"}'
```

Відповідь `"state": "loaded"` підтверджує успішне підключення до брокера.

Усі наступні запити (кроки 3-5) виконуються **від імені** щойно створеного `admin` — з його `access_token` у заголовку `Authorization: Bearer`. Без валідного токена цього користувача API відхилив би запит з `401 Unauthorized`.

### 5.4. Де фактично зберігаються логін/пароль і як HA підключається

Дані брокера **не** прописані в `configuration.yaml` (там лишається тільки дефолтний `default_config:`) — вони зберігаються в JSON-файлі всередині volume:

```
/config/.storage/core.config_entries
```
```json
{
  "broker": "127.0.0.1",
  "port": 1883,
  "username": "homeassistant",
  "password": "1234"
}
```

Механіка підключення при кожному старті/реконнекті:
1. MQTT-компонент HA читає ці дані з `core.config_entries`;
2. Ініціалізує внутрішній MQTT-клієнт (`paho-mqtt`), викликає `username_pw_set("homeassistant", "1234")`;
3. Відкриває TCP до `127.0.0.1:1883`, шле MQTT `CONNECT` з цими credentials усередині самого пакета;
4. Брокер звіряє хеш у `passwd` → повертає `CONNACK` → HA лишається з відкритим постійним з'єднанням.

При переподключенні (наприклад, після reload інтеграції) HA бере ті самі збережені дані заново — підтверджено логами:
```
Disconnected from MQTT server 127.0.0.1:1883 (Normal disconnection)
Connected to MQTT server 127.0.0.1:1883 (Success)
```

### 5.5. На які топіки підписується HA

Одразу після підключення HA автоматично підписується на десятки discovery-топіків (по одному на кожен тип entity + кілька вендорських — ESPHome, Tasmota, DSMR тощо, вбудовані "з коробки"):
```
homeassistant/sensor/+/+/config
homeassistant/switch/+/+/config
homeassistant/light/+/+/config
homeassistant/device/+/config
esphome/discover/#
tasmota/discovery/#
... (і ще ~20 аналогічних для інших доменів)
```

Це фіксований список, не залежний від конкретних пристроїв. А ось підписка на топік **конкретного** сенсора з'являється **динамічно** — тільки після того, як HA прочитає його discovery-конфіг:
```
Subscribing with mid: 76 to topics with qos: [('sensors/kitchen/temperature', 0)]
```

### 5.6. Перевірка: імітація сенсора → отримання даних у HA

**Публікація discovery-конфігу** (retained, щоб HA підхопив його одразу і сам створив entity):
```bash
docker run --rm --network host eclipse-mosquitto:2 \
  mosquitto_pub -h 127.0.0.1 -p 1883 -u homeassistant -P "1234" \
  -t 'homeassistant/sensor/my_sensor/config' -r -m '{
    "name": "sensor  Temperature",
    "state_topic": "sensors/my_sensor/temperature",
    "unit_of_measurement": "°C",
    "device_class": "temperature",
    "unique_id": "kitchen_temp_sensor_01"
  }'
```

**Публікація значення сенсора:**
```bash
docker run --rm --network host eclipse-mosquitto:2 \
  mosquitto_pub -h 127.0.0.1 -p 1883 -u homeassistant -P "1234" \
  -t 'sensors/kitchen/temperature' -m '23.7'
```

**Перевірка, що значення реально дійшло до HA:**
```bash
curl -s "http://localhost:8123/api/states/sensor.kitchen_temperature" \
  -H "Authorization: Bearer $TOKEN"
```
Результат:
```json
{
  "entity_id": "sensor.kitchen_temperature",
  "state": "23.7",
  "attributes": {
    "unit_of_measurement": "°C",
    "device_class": "temperature",
    "friendly_name": "Kitchen Temperature"
  }
}
```

Повторна публікація нового значення (`19.3`) одразу відобразилась у стані entity — підтверджено збігом часу `last_updated` з моментом публікації, тобто канал живий, а не одноразовий.

### 5.7. Що відбувається "під капотом" при отриманні повідомлення

1. Брокер бачить активну підписку HA на топік → шле `PUBLISH` у вже відкрите TCP-з'єднання;
2. MQTT-клієнт HA викликає callback, зареєстрований під час підписки (крок 5.5);
3. Callback передає payload у відповідний entity (`sensor.kitchen_temperature`);
4. Entity викликає `async_write_ha_state()` → оновлює State Machine HA і кидає подію `state_changed` у event bus;
5. На цю подію реагують: Recorder (пише історію в `home-assistant_v2.db`), відкриті WebSocket-клієнти (живе оновлення в браузері), автоматизації (якби були налаштовані).


