# n8n ile Kişiye Özel Toplu Mail

Mail adresindeki kullanıcı adından isim çıkarıp (`mehmet0@gmail.com` → **Mehmet**)
mail şablonundaki `[kişi adı]` alanını dolduran ve her adrese ayrı ayrı gönderen
basit bir n8n workflow'u.

```
Manual Trigger → Mail Listesi → İsim Çıkar ve Şablonu Doldur → Send Email (SMTP)
```

## Kurulum

1. n8n'i çalıştır (`npx n8n`) ve `http://localhost:5678` adresini aç.
2. Yeni workflow aç → **⋯ → Import from File** ile `workflow.json` dosyasını seç.
3. **Mail Listesi** node'unda örnek adresleri kendi listenle değiştir.
4. **İsim Çıkar ve Şablonu Doldur** node'unda mail metnini, logo linkini ve imzayı düzenle.
   `[kişi adı]` yer tutucusunu aynen bırak.
5. **Send Email** node'unda SMTP bağlantısı oluştur:
   - Host: `smtp.gmail.com`, Port: `465`, SSL/TLS: açık
   - User: Gmail adresin
   - Password: Gmail **uygulama şifresi** (2 Adımlı Doğrulama açık olmalı,
     https://myaccount.google.com/apppasswords)
6. From Email ve Subject alanlarını doldur.
7. Önce **sadece kendi adreslerinle** test et.

## İsim nasıl çıkarılıyor?

`@` öncesi alınır, rakamlar silinir, `.` `_` `-` işaretlerinde ilk parça alınır,
baş harf büyütülür (Türkçe uyumlu). `info@` gibi adreslerde isim yanlış çıkar,
göndermeden önce `isim` sütununu kontrol et.

## Dikkat

- Gerçek mail listelerini, şifreleri ve kişisel bilgileri **repoya koyma**.
- Toplu mail gönderirken alıcıların izni olmalı. Normal Gmail hesabı günde
  yaklaşık 500 mail gönderebilir; uzun listelerde araya **Wait** node'u ekle.
- Logo, mailde görünmesi için herkesin erişebildiği doğrudan bir resim linki olmalı.
