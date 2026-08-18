# Ortam değişkenleri

Bu liste `.env.example`, `turbo.json`, uygulama kaynakları, Supabase Edge
Functions ve salt okunur Vercel environment listelerinden çıkarılmıştır.
Değerler bilerek yazılmamıştır.

## İstemci/public değişkenleri

| Ad | Kullanıldığı yer | Zorunluluk | Not |
| --- | --- | --- | --- |
| `EXPO_PUBLIC_SUPABASE_URL` | `apps/mobile` | Zorunlu | Mobil bundle'a gömülür |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | `apps/mobile` | Zorunlu | Mobil bundle'a gömülür; service role anahtarı olamaz |
| `NEXT_PUBLIC_SUPABASE_URL` | `apps/web`, `apps/panel` | Zorunlu | Tarayıcı bundle'ına gömülür |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `apps/web`, `apps/panel` | Zorunlu | Tarayıcı bundle'ına gömülür; service role anahtarı olamaz |

Vercel'de `NEXT_PUBLIC_SUPABASE_URL` ve `NEXT_PUBLIC_SUPABASE_ANON_KEY` adları
hem `saran-web` hem `saran-panel` için Preview ve Production ortamlarında
tanımlıdır. Değerleri bu belgeye veya loglara yazmayın.

## Supabase Edge Function değişkenleri

| Ad | Kullanıldığı yer | Zorunluluk | Not |
| --- | --- | --- | --- |
| `SUPABASE_URL` | Tüm Edge Functions | Zorunlu | Supabase platformu tarafından yönetilip yönetilmediği doğrulanmalı |
| `SUPABASE_ANON_KEY` | Auth doğrulayan Edge Functions | Zorunlu | Public/anon anahtar; yine de server config olarak yönetilir |
| `SUPABASE_SERVICE_ROLE_KEY` | Tüm Edge Functions | Zorunlu | Çok hassas; hiçbir istemciye veya loga çıkmamalı |
| `RESEND_API_KEY` | `notify-email` | Opsiyonel/özelliğe bağlı | Yoksa function bilerek e-posta göndermeyi atlar |
| `NOTIFY_FROM` | `notify-email` | Opsiyonel/özelliğe bağlı | Gönderen adresi; Resend domain doğrulaması gerekir |

## `.env.example` içinde bulunan fakat kaynak kullanımında doğrulanmayan adlar

| Ad | Durum |
| --- | --- |
| `IYZICO_API_KEY` | `.env.example` içinde var; mevcut kaynak kodda doğrudan okunması bulunamadı |
| `IYZICO_SECRET_KEY` | `.env.example` içinde var; mevcut kaynak kodda doğrudan okunması bulunamadı |
| `IYZICO_BASE_URL` | `.env.example` içinde var; mevcut kaynak kodda doğrudan okunması bulunamadı |

Ödeme akışı şu anda Edge Function/uygulama mantığında farklı bir aşamada olabilir.
Bu değişkenlerin kaldırılması veya production'a eklenmesi karar verilmeden önce
ödeme entegrasyonu **doğrulanmalı**.

## Operasyon/CLI değişkenleri

| Ad | Nerede | Not |
|---|---|---|
| `VERCEL_TOKEN` | Operasyon sunucusu/CI | Vercel CLI salt okunur ve kontrollü deploy erişimi; uygulama runtime değişkeni değildir |

Supabase ve Expo CLI access token adları bu repoda tanımlı değildir. CI/CD
tasarımı yapılırken ilgili platformun secret store'una eklenecek adlar
**doğrulanmalı**.

## Ortam matrisi

| Yüzey | Development | Preview | Production |
| --- | --- | --- | --- |
| Web | Yerel env konumu doğrulanmalı | Vercel'de iki `NEXT_PUBLIC_*` adı tanımlı | Vercel'de iki `NEXT_PUBLIC_*` adı tanımlı |
| Panel | Yerel env konumu doğrulanmalı | Vercel'de iki `NEXT_PUBLIC_*` adı tanımlı | Vercel'de iki `NEXT_PUBLIC_*` adı tanımlı |
| Mobil | Yerel `.env` kullanımı kaynakta belirtilmiş | `eas.json` içinde iki `EXPO_PUBLIC_*` adı mevcut | `eas.json` içinde iki `EXPO_PUBLIC_*` adı mevcut |
| Edge Functions | Yerel Supabase env | Staging proje/env yapısı doğrulanmalı | Supabase secrets |

## Değişken ekleme kontrol listesi

1. Değişkenin public mi server-only mi olduğuna karar verin.
2. Secret ise `NEXT_PUBLIC_` veya `EXPO_PUBLIC_` öneki kullanmayın.
3. İlgili platformun secret/env store'una yalnız gerekli ortamlarda ekleyin.
4. `turbo.json#globalEnv` listesine eklenmesi gerekip gerekmediğini kontrol edin.
5. `.env.example`a yalnız adı ve açıklamayı ekleyin; gerçek değer eklemeyin.
6. Preview build ile eksik/değişmiş config davranışını test edin.
7. Logların değişken değerini basmadığını doğrulayın.
