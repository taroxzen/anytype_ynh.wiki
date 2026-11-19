# 🚀 Kurulum

## ✅ Gereksinimler

| Gereksinim | Minimum |
|---|---|
| 🖥️ YunoHost | 12.1.17 veya üzeri |
| 🐳 Docker | Compose eklentisi v2 |
| 🧠 RAM | ~1 GiB boş |
| 🔌 Portlar | TCP 1001-1006, UDP 1011-1016 |

## 📦 Kurulum

~~~bash
sudo yunohost app install https://github.com/taroxzen/anytype_ynh
~~~

| Adım | İşlem |
|---|---|
| 1️⃣ | Resmi compose deposu `/opt/any-sync` içine klonlanır |
| 2️⃣ | S3 / Garage secret'ları rastgele üretilir |
| 3️⃣ | `EXTERNAL_LISTEN_HOSTS` sorulur, `.env` yazılır |
| 4️⃣ | Konteynerlar başlatılır |

> ⚠️ Cloudflare arkasındaki domain değil, **sunucunun gerçek IP'sini** gir.

## 🔗 İstemciyi bağlama

1. 📥 `/opt/any-sync/etc/client.yml` dosyasını al.
2. ⚙️ Anytype → Ayarlar → Ağ değiştir → Self-hosted → İçe aktar.
3. 🔑 Hesabını oluştur, kurtarma cümlesini kaydet.

## ✅ Doğrulama

~~~bash
cd /opt/any-sync && sudo docker compose ps
sudo docker logs --tail 20 any-sync-netcheck-1
~~~