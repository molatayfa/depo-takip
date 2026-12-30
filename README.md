# Horoz Makine – Mobil Depo ve Stok Takip Sistemi

CENG 409 Sistem Analizi ve Tasarımı dönem projesi (2026-2027). Horoz Makine hayali bir firmadır; veriler sentetiktir.

**Canlı uygulama:** https://horozdepo.vercel.app

## Özellikler
- Personel ID ile giriş; personel, sorumlu ve süreli vekil yetkileri
- Ürün ve depo yönetimi, koda/ada/raf koduna göre arama
- Stok girişi, çıkışı ve toplu işlem sepeti
- Teslim onaylı depo transferi (teslim al / reddet)
- Sayım düzeltmesi (yalnızca sorumlu veya vekil, açıklama zorunlu)
- Hareket geçmişi, kritik stok ve son kullanma tarihi uyarıları

## Güvenlik ve veri bütünlüğü
- Yetki ve stok kontrolleri veritabanında yapılır
- Negatif stok engellenir, eşzamanlı işlemlerde stok satırı kilitlenir
- İşlem anahtarı ile çift kayıt önlenir

## Kullanılan araçlar
HTML, CSS, JavaScript · Supabase (Auth, PostgreSQL, Edge Functions) · Vercel · GitHub · Yapay zekâ asistanı

## Kullanım
1. Canlı adresi açın.
2. Size verilen Personel ID ve şifreyle giriş yapın (P001: sorumlu, P002-P003: personel).
3. Menüden işlem seçin.

Şifreler bu depoda paylaşılmaz; öğretim elemanına ayrıca iletilir.

## Dosyalar
- `index.html`: uygulamanın tamamı. Vercel, `main` dalındaki her değişikliği yayınlar.

## Bilinen sınırlamalar
Çevrimdışı çalışma, anlık bildirim ve ölçü birimi dönüşümü yoktur.
