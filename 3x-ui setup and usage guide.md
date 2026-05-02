# Развёртывание 3X-UI в Docker-контейнере
## Начало — установка всего нужного
### 0. Арендуй VPS сервер. Желательная пропускная способность интернет канала 100+ МБит/сек

### 1. Install Docker + compose
```bash
apt update
apt install docker.io docker-compose

# Проверяем установку
docker --version
docker-compose --version
```

### 2. Скачать сам 3x-ui, собственно
#### Полные инструкции:
##### Узнать какое железо на сервере, для загрузки нужного архива
```bash
ARCH=$(uname -m)
case "${ARCH}" in
  x86_64 | x64 | amd64) XUI_ARCH="amd64" ;;
  i*86 | x86) XUI_ARCH="386" ;;
  armv8* | armv8 | arm64 | aarch64) XUI_ARCH="arm64" ;;
  armv7* | armv7) XUI_ARCH="armv7" ;;
  armv6* | armv6) XUI_ARCH="armv6" ;;
  armv5* | armv5) XUI_ARCH="armv5" ;;
  s390x) XUI_ARCH="s390x" ;;
  *) XUI_ARCH="amd64" ;;
esac
echo $XUI_ARCH
```
##### Далее
```bash
wget https://github.com/MHSanaei/3x-ui/releases/latest/download/x-ui-linux-${XUI_ARCH}.tar.gz

# ИЛИ вариант 2: с другого сервера по scp (пример)
# scp user@192.168.1.100:/path/to/x-ui-linux-amd64.tar.gz .

# ИЛИ вариант 3: curl (альтернатива wget)
# curl -L -o x-ui-linux-${XUI_ARCH}.tar.gz https://github.com/MHSanaei/3x-ui/releases/latest/download/x-ui-linux-${XUI_ARCH}.tar.gz
```

##### Распаковать и посмотреть что есть
```bash
# Распаковываем архив
tar zxvf x-ui-linux-${XUI_ARCH}.tar.gz  # внутри всё уже в папке x-ui -- просто распаковать
# Смотрим, по приколу
ls -la x-ui/
```

#### Пример для обоих моих серверов (повезло-повезло):
```bash
wget https://github.com/MHSanaei/3x-ui/releases/latest/download/x-ui-linux-amd64.tar.gz
tar zxvf x-ui-linux-amd64.tar.gz
ls -la x-ui/
```



### 2.5. хз зачем — я root, но пусть
```bash
# Добавляем пользователя в группу docker (чтобы не использовать sudo)
sudo usermod -aG docker $USER
```


---

## Подготовка файлов контейнера
### 0. Создаём отдельную папку, в которой будет храниться всё
*docker-файлы, база данных для 3x-ui, и сам контейнер тут же будет*

*где вам удобно (`~/3x-ui-docker` будет использоваться далее в инструкции)*
```bash
# для себя можете выбрать любую другую директорию
mkdir ~/3x-ui-docker
cd ~/3x-ui-docker
```

### 1. `nano Dockerfile`
```dockerfile
# Используем минимальный Linux -- Alpine Linux
FROM alpine:3.23.3

# Устанавливаем необходимые пакеты для работы
RUN apk add --no-cache \
    bash \
    ca-certificates \
    curl \
    openssl \
    sqlite \
    tzdata \
    && update-ca-certificates

# Создаем структуру директорий
RUN mkdir -p /app /etc/x-ui /var/log/x-ui /root/cert

# Копируем распакованный x-ui из текущей директории
COPY x-ui/ /app/

# Делаем исполняемые файлы запускаемыми
RUN chmod +x /app/x-ui /app/bin/xray-linux-* /app/x-ui.sh

# Создаем симлинк для удобства
RUN ln -s /app/x-ui.sh /usr/local/bin/x-ui

# Устанавливаем рабочую директорию
WORKDIR /app

# Открываем порт панели (стандартный для 3x-ui в Docker)
EXPOSE 2053

# Точка монтирования для базы данных и сертификатов
VOLUME ["/etc/x-ui", "/root/cert", "/var/log/x-ui"]

# Запускаем панель
CMD ["/app/x-ui"]
```

### 2. `nano docker-compose.yaml`
```yaml
version: '3.8'

services:
  3x-ui:
    build: .
    container_name: 3x-ui
    network_mode: host
    restart: unless-stopped
    volumes:
      - ./data/db/:/etc/x-ui/
      - ./data/cert/:/root/cert/
      - ./data/logs/:/var/log/x-ui/
    environment:
      - TZ=Europe/Moscow
      - XRAY_VMESS_AEAD_FORCED=false
      - XUI_ENABLE_FAIL2BAN=true
    tty: true
    stdin_open: true
```

### 3. Создаём структуру данных и SSL-сертификаты
```bash
# Создаем папки для данных (данные тут сохраняются при перезагрузках docker и всего сервера)
mkdir -p data/db data/cert data/logs

# Создаем самоподписанный сертификат (вариант 1: для IP)
cd data/cert

openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout private.key \
  -out cert.crt \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=$(curl -s ifconfig.me)"

# ИЛИ вариант 2: для localhost (если не нужен внешний доступ)
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout private.key \
  -out cert.crt \
  -subj "/C=US/ST=State/L=City/O=Organization/CN=localhost"


# вернуться обратно в папку 3x-ui-docker
cd ../..
```

## Стартуем Docker
### Собираем
```bash
docker-compose build

# ИЛИ без docker-compose:
# docker build -t 3x-ui:local .
```
### Запускаем
```bash
# Запуск через docker-compose
docker-compose up -d

# Проверяем, что контейнер запустился
docker-compose ps

# Смотрим логи
docker-compose logs -f
# Нажмите Ctrl+C для выхода
```

## Подключаемся к панели и меняем настройки:
### *В браузере*
`http://IP-server:2053`
Именно HTTP, не HTTPS! (сертификаты ещё не добавлены, так что HTTPS не разрешается)
Логин и пароль по умолчанию: `admin` - `admin`

### 💅 Смена данных для входа
1) Открыть *Настройки — Учётная запись — Учётные данные администратора* (http://localhost:2054/panel/settings)
   English: *Panel Settings — Authentication — Admin credentials*
2) Сменить данные для входа (было: `admin`/`admin`)

### Сертификаты (по сути, чтобы убрать предупрждение):
1) Открыть *Настройки — Панель — Сертификаты* (`http://ip:2053/panel/settings`)
   English: *Panel Settings — General — Certificaties*
2) Указать пути (*сертификат мы генерировали на своём сервере, которые Dockerfile копирует в наш контейнер*):
   1. `/root/cert/cert.crt` — "Public Key Path" / "Путь к файлу публичного ключа сертификата панели"
   2. `/root/cert/private.key` — "Private Key Path" / "Путь к файлу приватного ключа сертификата панели"

---

# 🛡 БЕЗОПАСНОСТЬ Блокировка панели, кроме ssh-тунеля
Нужно, чтобы злоумышленник не мог открыть нашу панель просто зайдя в браузере по `http://сервер_IP:2053`
0) Зайти в панель (логиниться и всё такое)
1) *Настройки — Панель — Основные настройки*
   English: *Panel Settings — General — General*
2) "Listen IP" / "IP-адрес для управления панелью" — `127.0.0.1`

Так мы сообщаем нашей 3X-UI панели:
> "никого не слушай, интернет — зло. Слушайся только своего хоста (наш сервер)"

### Как же тогда управлять панелью?
У себя на ПК создать SSH-тунель до сервера с пробросом портов:
```bash
ssh -L 8080:127.0.0.1:2053 -t user_name@server_ip "bash; clear"
```
1) `-L` — проброс портов
  * `8080` — порт на ПК
  * `127.0.0.1` — адрес на сервере. Обращаться к самому серверу (localhost сервера)
  * `2053` — порт на сервере (порт 3x-ui панели, по умолчанию стоит — 2053)
2) `-t` — выполни такие-то команды при подключении на сервер
  * `"bach; clear" — войди в bash и очисти вывод, чтоб не было большого приветствия от сервера
3) user_name@server_ip — данные для входа на твой (арендованный?) сервер

### Сокращённый вариант команды (без команд на сервере, только для подключения к 3x-ui панели):
```bash
ssh -L 8080:127.0.0.1:2053 user@your-server-ip -N
```
Пояснение: 
1) `-L port_pc:server_ip:port_3x-ui` — проброс портов
2) Данные для подключения к серверу
3) `-N` означает "No command execution" — *мне только спросить*
   ("эй, компутер, подключись к серверу, но команды на нём не выполняй")

# Добавление протоколов и пользователей
## Протокол VLESS
В боковом меню: *Подключения — Создать подключение*
English: *Inbounds — Add Inbounds*

Пример настроек:
* Protocol: vless
* Port: 443 (стандартный порт https)
* Client: оставить как есть [*и так сойдёт для первого*]
* Security: Reality
  * uTLS: chrome (маскировка под Chrome браузер)
  * Target + SNI: *натыкать что-то случайно из предложенного ЛИБО в интернете поискать. **Ключевые слова**: Reality, сайт донор*
  * Public key + Private key: *нажмите на кнопку "Get New Cert" ниже*
* Sniffing
  * Enabled — ✅ (да, включить)
  * оставить новопоявившиеся настройки как есть

*Всё, что не описано в примере, оставить по умолчанию*

## Добавление пользователей к протоколу
*Пользователи — Таблица — Столбец "Меню" — Три точки — Добавить клиента*
English: *Inbounds — Table — Column "Menu" — Three points — Add Client*

Изменить **Flow** на `xtls-rprx-vision` (без UDP!)
*Остальное можете менять на своё усмотрение*

## Включение и отключение пользователей:
В той же таблице можете нажать на "+" (плюсик) и у конкретного протокола развернётся список с клиентами
Возможности:
* Получить QR-код для подключения клиента *(или скопировать ссылку в буффер обмена, если нажать на этот QR-код ЛКМ, левой кнопкой мыши)*
* Редактировать клиента
* Посмотреть информацию о клиенте
* Сбросить трафик (если вы настраивали ограничение трафика)
* Удалить клиента

**ВАЖНО!**
При генерации QR-кода нажмите на шестерёнку и включите "Use IPv4 for host".
Иначе QR-код/vless-ссылка будет подключать клиента к localhost, а не к вашему (арендованному) серверу



---
---
---



# Дополнительные команды:
## Полный рестарт (при изменении файлов):
```bash
# Останавливаем
docker-compose down

# Удаляем старый образ (опционально)
docker rmi 3x-ui-docker_3x-ui

# Пересобираем
docker-compose build --no-cache

# Запускаем
docker-compose up -d

# Проверяем логи, чтобы увидеть инициализацию
docker-compose logs -f
```

## Подключиться к контейнеру:
```bash
cd ~/3x-ui-docker
docker exec -it 3x-ui sh  # docker, пж, пжлст, пожалуйста, открой мне shell внутри контейнера, я там настроечки поменяю и всё"

# уже внутри контейнера
# делаете что надо
## пример ниже
```

## Сбросить пароль учётки панели либо удалить всё нахер, если не получается
### Сброс пароля
```bash
# где мы: сервер
## 1) Входим в контейнер
cd ~/3x-ui-docker
docker exec -it 3x-ui sh

# где мы: сервер/контейнер_3x-ui
## 1.5) Скачать sqlite3. По умолчанию в Alpine Linux (наш контейнер) не установлен
apk add sqlite3

# где мы: сервер/контейнер_3x-ui
## 2) Заходим в базу данных 3X-UI
sqlite3 /etc/x-ui/x-ui.db

# где мы: сервер/контейнер_3x-ui/SQLite
## 3) Смотрим пользователей от панели 3X-UI
SELECT username, password FROM users;

# где мы: сервер/контейнер_3x-ui/SQLite
## 4) Сбрасываем пароль
## DeepSeek писал, что это хэш пароля, равный admin
##   то есть так пароль сбросится до `admin`
UPDATE users SET password = '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi' WHERE username = 'admin';


## Выходим из SQLite
.exit
## Выходим из контейнера
exit

## Перезагружаем контейнер
docker restart 3x-ui
```

### Удаление БД
> ⚠️ ВНИМАНИЕ: Это удалит всех пользователей, настройки inbounds и статистику!  
> Панель создаст новую БД с пользователем `admin`/`admin` (логин/пароль) по умолчанию при перезапуске.  

```bash
docker exec -it 3x-ui sh
rm /etc/x-ui/x-ui.db
exit

docker-compose restart 3x-ui
#либо
docker restart 3x-ui
```


## Сброс WebBase Path
Ошибка в браузере:
"""
Эта localhost не найдена
Веб-страница для веб-адреса не найдена: https://localhost:2053/
HTTP ERROR 404
"""
Хотя вы и порты пробросили через ssh-тунель и всё-всё-всё вроле бы правильно.
Панель могла "переехать" на другой путь, например: https://localhost:2053/UjFOsomtbqbFaezQyU/
Зачем? "Так безопаснее", но не очень удобно — придётся запоминать и этот набор букв вместе со всеми паролями сервера и панели 3X-UI.

### Как найти этот набор букв:
Одной командой, если `sqlite` внутри контейнера установлено:
```bash
docker exec 3x-ui sqlite3 /etc/x-ui/x-ui.db "SELECT value FROM settings WHERE key='webBasePath';"
```

```bash
# где мы: сервер
cd ~/3x-ui-docker
docker exec -it 3x-ui sh

# где мы: сервер/контейнер
## установить sqlite
apk add sqlite

sqlite3 /etc/x-ui/x-ui.db

# где мы: сервер/контейнер/SQLite
SELECT value FROM settings WHERE key='webBasePath';"
.exit  # из SQLite
exit  # из контейнера
```



[TODO: добавить скриншоты]
