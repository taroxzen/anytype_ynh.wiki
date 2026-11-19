# ⚙️ Yapılandırma

## 📄 `.env` parametreleri

| Parametre | Açıklama | Öneri |
|---|---|---|
| `EXTERNAL_LISTEN_HOSTS` | İstemcilerin bağlanacağı adres | Sunucu IP'si |
| `ANY_SYNC_DAEMONS_MEMORY_LIMIT` | Her daemon bellek sınırı | Küçük VPS: `200M` |
| `REDIS_MAXMEMORY` | Redis bellek sınırı | `64mb` |
| `STORAGE_DIR` | Veri dizini | `./storage` |
| `AWS_ACCESS_KEY_ID` | S3 erişim anahtarı | Kurulumda üretilir |
| `AWS_SECRET_ACCESS_KEY` | S3 gizli anahtar | Kurulumda üretilir |
| `GARAGE_RPC_SECRET` | Garage RPC sırrı | Kurulumda üretilir |

Dosya: `/opt/any-sync/.env` — değişiklikten sonra `docker compose up -d`.

## 🔌 Portlar

| Servis | TCP | UDP |
|---|---|---|
| Node 1 / 2 / 3 | 1001 / 1002 / 1003 | 1011 / 1012 / 1013 |
| Coordinator | 1004 | 1014 |
| Filenode | 1005 | 1015 |
| Consensusnode | 1006 | 1016 |

## 💾 Yedekleme

~~~bash
sudo yunohost backup create --apps anytype
sudo yunohost backup restore <archive-id> --apps anytype
~~~

## ⬆️ Güncelleme

~~~bash
sudo yunohost app upgrade anytype -u https://github.com/taroxzen/anytype_ynh
~~~

> 🤖 AI destekli paket: değişiklik yapmadan önce script'leri oku.