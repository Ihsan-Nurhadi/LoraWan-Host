# LoRaWAN Network Server (ChirpStack v4) — Docker + GitHub

Project Docker Compose **ChirpStack v4** yang siap di-push ke GitHub dan dijalankan langsung di VPS (`110.232.92.134` / `dev.nayakacloud.com:3022`).

## Struktur Project

```text
.
├── docker-compose.yml
├── .env.example
├── .gitignore
└── configuration/
    ├── chirpstack/
    │   ├── chirpstack.toml
    │   └── region_as923_2.toml
    ├── chirpstack-gateway-bridge/
    │   ├── chirpstack-gateway-bridge.toml
    │   └── chirpstack-gateway-bridge-basicstation-as923_2.toml
    ├── mosquitto/
    │   └── mosquitto.conf
    └── postgresql/initdb/
        └── 001-chirpstack_extensions.sh
```

## 1. Push ke GitHub (dari komputer lokal)

```bash
git init
git add .
git commit -m "Initial ChirpStack v4 Docker setup"
git branch -M main
git remote add origin https://github.com/<USERNAME>/<REPO>.git
git push -u origin main
```

> File `.env` sudah ada di `.gitignore` sehingga secret tidak akan ikut ter-push ke GitHub.

## 2. Deploy di VPS (`110.232.92.134`)

Pastikan **Docker** & **Docker Compose** sudah terinstall di VPS, lalu:

```bash
git clone https://github.com/<USERNAME>/<REPO>.git /opt/lorawan-lns
cd /opt/lorawan-lns
cp .env.example .env
```

Edit `.env` dan isi `POSTGRES_PASSWORD` serta `API_SECRET` (generate secret dengan `openssl rand -base64 32`):

```bash
nano .env
```

Pastikan permission script initdb PostgreSQL executable, lalu jalankan stack:

```bash
chmod +x configuration/postgresql/initdb/001-chirpstack_extensions.sh
docker compose up -d
docker compose ps
```

## 3. Akses & Port

| Layanan | Alamat / Port | Protokol |
| :--- | :--- | :--- |
| ChirpStack Web UI | `http://dev.nayakacloud.com:3022` | TCP |
| Semtech UDP Gateway | `dev.nayakacloud.com:1700` | UDP |
| Basics Station Gateway | `ws://dev.nayakacloud.com:3023` | TCP |
| REST API (internal) | `127.0.0.1:8090` | TCP |
| Mosquitto MQTT (internal) | Hanya di jaringan internal Docker (`mosquitto:1883`, tidak diekspos ke host) | TCP |

- Login awal Web UI: `admin` / `admin` *(segera ganti password setelah login pertama)*.
- Pastikan port **`3022/tcp`**, **`1700/udp`**, dan **`3023/tcp`** dibuka di firewall VPS (UFW / Security Group provider).

## 4. Update Konfigurasi via GitHub

Setiap ada perubahan di repo GitHub:

```bash
cd /opt/lorawan-lns
git pull
docker compose up -d
```

## 5. Perintah Berguna

```bash
docker compose logs -f chirpstack
docker compose restart
docker compose down
```
