# Supabase deploy süreci

## Repo içindeki Supabase yapısı

- Yerel config: `supabase/config.toml`
- Yerel proje kimliği: `saran`
- PostgreSQL majör sürümü: 15
- Migration'lar: `supabase/migrations/0001_*.sql` ile `0018_*.sql`
- Seed: `supabase/seed.sql`
- Edge Functions:
  - `admin-create-nurse`
  - `approve-plan`
  - `confirm-payment`
  - `delete-account`
  - `notify-email`
  - `reject-payment`

Production Supabase project ref'i ve organizasyon sahipliği repoda operasyonel
bir kaynak olarak belgelenmemiştir; Dashboard veya yetkili CLI hesabında
**doğrulanmalı**. Ortam değişkeni değerlerinden project ref çıkarmayı otomasyon
veya dokümantasyon standardı olarak kullanmayın.

## 1. CLI ve giriş

README, CLI'yi pnpm üzerinden çalıştırır:

```bash
pnpm dlx supabase --version
pnpm dlx supabase login
```

CI ortamında interaktif login yerine platformun desteklediği access token secret
yöntemi kullanılmalıdır. Token adı ve CI sağlayıcısı **doğrulanmalı**.

## 2. Yerel doğrulama

Docker çalışırken:

```bash
pnpm dlx supabase start
pnpm dlx supabase db reset
pnpm dlx supabase status
```

`db reset`, tüm migration'ları sıfır veritabanına uygular ve config izin veriyorsa
seed'i çalıştırır. Yerel veriyi siler; production'a karşı kullanılmaz.

Uygulamalardaki kritik akışları yerel Supabase ile test edin:

- kayıt/giriş ve şifre sıfırlama
- anonim değerlendirme ve fotoğraf yükleme
- hemşire/admin rol sınırları
- plan onayı ve ödeme durumları
- mesaj/fotoğraf erişimi
- hesap silme
- RLS ile başka hastanın verisine erişimin engellenmesi

## 3. Production projesine link

```bash
pnpm dlx supabase link --project-ref <PROJECT_REF>
```

Komut remote Postgres parolası isteyebilir. Parolayı shell history, PR veya
loglara yazmayın. Link sonrası oluşan geçici dosyalar `supabase/.temp/` altında
olmalı ve `.gitignore` kapsamındadır.

## 4. Migration deploy

Önce dry-run:

```bash
pnpm dlx supabase db push --linked --dry-run
```

Çıktıdaki migration listesini PR ile karşılaştırın. Production backup/PITR ve
bakım penceresi **doğrulandıktan sonra**:

```bash
pnpm dlx supabase db push --linked
```

Kurallar:

- `--include-all` yalnız remote history ile yerel history bilinçli olarak
  uzlaştırılıyorsa kullanılmalıdır.
- `--include-seed` production'da varsayılan değildir. `supabase/seed.sql`
  production verisi için ayrıca incelenmeden çalıştırılmamalıdır.
- Kolon/tablo silme, tip daraltma ve RLS gevşetme yıkıcı değişiklik sayılır;
  ayrı onay ve geri dönüş SQL'i gerektirir.
- Migration uygulandıktan sonra migration history ve kritik sorgular doğrulanır.

## 5. Edge Function secret'ları

Kaynak kodda kullanılan sunucu tarafı adları:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `RESEND_API_KEY`
- `NOTIFY_FROM`

Supabase platformu ilk üç değişkenin bir bölümünü otomatik sağlayabilir; hangi
değişkenlerin platform tarafından yönetildiği mevcut production proje için
**doğrulanmalı**. Yönetilen secret'ları gereksiz yere tekrar tanımlamayın.

Secret değerlerini komut geçmişine yazmamak için korumalı bir env dosyası veya
CI secret store kullanın:

```bash
pnpm dlx supabase secrets set --env-file <SECRET_ENV_FILE>
```

`<SECRET_ENV_FILE>` repoya eklenmemeli ve işlem sonrası güvenli biçimde
saklanmalı/silinmelidir.

## 6. Edge Function deploy

Yalnız değişen function'ı yayınlamak tercih edilir:

```bash
pnpm dlx supabase functions deploy <FUNCTION_NAME>
```

Tüm function'ları yayınlamak mümkündür, ancak daha geniş etki nedeniyle ayrıca
doğrulama gerektirir:

```bash
pnpm dlx supabase functions deploy
```

`--no-verify-jwt` varsayılan güvenlik davranışını değiştirir. Function'ın anonim
erişim gereksinimi ve kendi auth kontrolü kod incelemesiyle doğrulanmadan bu
bayrağı kullanmayın.

## 7. Deploy sonrası kontrol

- Migration geçmişi beklenen son dosyayı içeriyor.
- Edge Function deploy durumları başarılı.
- Auth redirect URL'leri web ve mobil deep-link akışlarıyla uyumlu.
- Storage bucket ve policy'leri yalnız beklenen rollerin erişimine açık.
- RLS testleri hasta, hemşire, admin ve anonim rollerle tekrarlandı.
- `notify-email`, `RESEND_API_KEY` yoksa bilerek `skipped` döner; production mail
  davranışı ve `NOTIFY_FROM` gönderen domain doğrulaması **doğrulanmalı**.
- Supabase loglarında secret veya sağlık verisi bulunmuyor.

## 8. Geri dönüş

Repoda otomatik down migration yoktur. Hatalı migration için:

1. Yeni yazmaları durdurmanın gerekip gerekmediğini değerlendirin.
2. Uygulama deploy'unu uyumlu sürüme alın.
3. Önceden hazırlanmış telafi migration'ını uygulayın.
4. Veri kaybı varsa doğrulanmış backup/PITR prosedürünü kullanın.

Production backup saklama süresi, PITR planı ve kurtarma tatbikatı
**doğrulanmalı**.
