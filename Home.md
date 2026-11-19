# 🏠 anytype_ynh Wiki

Self-hosted **any-sync / Anytype** için YunoHost paketi. 🔐 Uçtan uca şifreli, 🔄 eşler arası çalışan.

> 🤖 Bu proje AI yardımıyla hazırlandı. Üretimde kullanmadan önce script'leri gözden geçir.

| 🏷️ | Bilgi |
|---|---|
| 📦 | YunoHost app (packaging v2) |
| 🔐 | Uçtan uca şifreleme |
| 🌍 | Eşler arası senkron |
| 🧱 | Docker Compose v2 |
| 📄 | Lisans: AGPL-3.0 |
| 🔗 | https://github.com/taroxzen/anytype_ynh |

## 📚 Sayfalar

| Sayfa | İçerik |
|---|---|
| [[Kurulum]] | Gereksinimler, kurulum, istemci import |
| [[Yapılandırma]] | `.env`, portlar, bellek, yedekleme |
| [[SSS]] | Sık sorulan sorular ve sorun giderme |

## 🚀 Hızlı başlangıç

~~~bash
sudo yunohost app install https://github.com/taroxzen/anytype_ynh
~~~

Sonra `/opt/any-sync/etc/client.yml` dosyasını Anytype → Ayarlar → Ağ değiştir ekranına import et.

## ⚠️ Uyarı

Resmi bir YunoHost veya Anytype paketi değildir. Anytype istemcisinin ticari kullanım kısıtları olabilir.