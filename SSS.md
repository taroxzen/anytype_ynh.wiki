# ❓ Sık sorulan sorular

| 🙋 Soru | 💡 Cevap |
|---|---|
| Sunucuda kullanıcı kaydı var mı? | ❌ Yok. Hesap Anytype uygulamasında cihazında oluşur. |
| Veriler şifreli mi? | ✅ Evet, uçtan uca. Sunucu sadece şifreli blok görür. |
| Gerçekten eşler arası mı? | ✅ Space'ler 3 sync node üzerinden eşler arasında senkron olur. |
| Web arayüzü var mı? | ❌ Yok. `client.yml` ile istemciden bağlanılır. |
| `tbtek.site/anytype` ne yapar? | Sadece YunoHost panel kaydı; orada web sayfası yok. |
| Kaç RAM gerekir? | ~1 GiB. Küçük VPS'te daemon limitini `200M` yap. |
| Hangi portlar açık olmalı? | TCP 1001-1006 ve UDP 1011-1016. |
| client.yml'yi paylaşabilir miyim? | ⚠️ Elinde olan ağa katılabilir, dikkatli ol. |
| Resmi paket mi? | ❌ Hayır, resmi değil; AGPL-3.0 lisanslı. |
| Sorun bildirimi nereye? | 🔐 Security sekmesindeki özel bildirim formuna. |

## 🆘 Sorun giderme

| Belirti | Çözüm |
|---|---|
| İstemci 'Syncing...' takılı | `EXTERNAL_LISTEN_HOSTS` değerini kontrol et |
| Port kapalı | Firewall / VPS panelinde TCP+UDP izinleri |
| Konteyner başlamıyor | `sudo docker logs <container>` |
| Yedek alma hatası | `yunohost log share <id>` ile log paylaş |

> 🤖 Bu proje AI yardımıyla hazırlandı.