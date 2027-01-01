# Telegram Muhasebe botu · Kullanım kılavuzu

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · **Türkçe** · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Grup gelir ve giderlerini ad olarak kaydet. Defterleri görüntüleyin ve özel bir kontrol panelinde izinleri ve bot ayarlarını yönetin.

[Ürün sayfası](https://krgbot.com/intl/tr/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_tr) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tüm botlar](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/tr.md)

## Özellikler

- Gelir, harcama, isim ve notları kaydet. Gerekirse kaydetmeden önce miktarları hesapla.
- Tüm girdileri, son 1 ile 7 gün arasındakileri veya belirli bir isim için kayıtları görüntüle.
- Son girdiyi geri al veya seçili grup defterini temizle. Önce web eylemlerini görüntüle ve onayla.
- Operatörleri ve kontrol defter erişimi ve grup izni takdim.
- Botun adını ve komutlarını düzenleyebilirsiniz. Bot ve web sitesi bir defter paylaşır.

## Kullanım kılavuzu

### 1. Günlük işlemler

Bota grupta mesaj izni verin. Sahip 开始记账 gönderir; diğer operatörler yetki ister. +100#货款 gelir, -50#运费 gider, +1000 张三 ad kaydıdır. +89\*6.3#货款 hesaplar ve kaydeder; 2+5\*3 yalnızca hesaplar. Dönen tutar, not ve toplamı kontrol edin.

### 2. Mesajlar ve ayarlar

查账 tümü, 查账3 son üç gün, 查账/张三 ad veya not aramasıdır; gün aralığı 1–7. Komutları değiştirirseniz kayıtlı olanları kullanın. /start ve /help geçerliyse menüye girer; Çince komutlara ek eğik çizgi gerekmez. Web komut doldurma yalnızca hazırlar, çalıştırmaz.

### 3. Kontrol ve izinler

Grup seçin veya doğrulanmış ID girin; yön, tutar, not ve isteğe bağlı çarpanı doldurup asıl komutu önizleyerek onaylayın. Web sonuçları yalnızca çalışma alanında görünür; gruba ek mesaj göndermez. 撤回 son kaydı siler, 清账 seçilen grubu temizler. Grup operatörleri temizleyemez veya yetki yönetemez. Yalnızca yetkililere ayrı anahtar verin; iptal edilen anahtar çalışmaz. Sırada olmak tamamlanmak değildir.

## Sık sorulan sorular

### Web komutları gruba mesajlar gönderir mi?

Sonuçlar sadece tabloda görüntülenir. Grup' a ek mesaj gönderilmiyor.

### Grubun hesap defteri neden görünmüyor?

Botu gruba ekle. Sahip veya yetkilendirilmiş bir operatör girişleri kaydetmeye başlamalı. Sonra grup listesini yeniden yükle.

### Grup operatörleri her grubu yönetebilir mi?

Sadece belirlenen gruplara erişim sağlayabilirler. Defterleri temizleyemez, küresel ayarları değiştiremez veya izinleri yönetemezler.

### Veriler her şeyi bir arada yapan botla paylaşılıyor mu?

Hayır. Her muhasebe botunun kendi büyük defter ve izinleri vardır.
