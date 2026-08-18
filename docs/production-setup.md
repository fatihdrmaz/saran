# Production kurulumu

Bu belge monorepo'nun production öncesi hazırlanmasını ve üç çalışma yüzeyinin
birbirleriyle tutarlı biçimde yayınlanmasını anlatır:

- `apps/web`: Next.js pazarlama sitesi ve hasta web akışları
- `apps/panel`: Next.js hemşire/admin paneli
- `apps/mobile`: Expo / React Native hasta uygulaması
- `supabase`: veritabanı migration'ları ve Edge Functions

Platforma özel komutlar için ayrıca Vercel, Supabase ve Expo/EAS belgelerine
bakın.

## 1. Ön koşullar

Repoda doğrulanan sürüm ve araçlar:

- Paket yöneticisi: `pnpm@10.22.0` (`package.json#packageManager`)
- TypeScript: `~6.0.3`
- Turborepo: `^2.5.0`
- Vercel production runtime: Node.js `24.x`
- Supabase yerel geliştirme: Docker ve Supabase CLI
- Mobil build: EAS CLI `>=13.0.0` (`apps/mobile/eas.json`)

Yerel Node.js sürümü repoda `.nvmrc` veya `.node-version` ile sabitlenmemiştir.
Vercel ile aynı majör sürümü kullanmak mantıklıdır, ancak yerel/CI Node.js sürümü
**doğrulanmalı** ve daha sonra repoda sabitlenmelidir.

Kurulum örneği:

```bash
git clone https://github.com/fatihdrmaz/saran.git
cd saran

# pnpm 10.22.0 sistemde yoksa kurun.
npm install --global pnpm@10.22.0

pnpm install --frozen-lockfile
```

`.npmrc`, Expo/Metro uyumluluğu için hoisted `node_modules` kullanır. Bu dosyayı
atlamayın ve npm/yarn ile yeni lockfile üretmeyin.

## 2. Ortam değişkenleri

Değişken adları ve hangi yüzeyde kullanıldıkları için
[environment-variables.md](./environment-variables.md) belgesine bakın.

Yerel başlangıç için:

```bash
cp .env.example .env
```

Next.js'in `apps/web` ve `apps/panel` köklerinden çalıştırıldığında monorepo
kökündeki `.env` dosyasını okuyup okumadığı mevcut belgelerden kesin değildir.
Gerekirse uygulama köklerinde `.env.local` kullanımı **doğrulanmalı**. Secret
dosyaları `.gitignore` kapsamındadır; yine de commit öncesi `git status` kontrolü
yapın.

## 3. Yerel doğrulama

Supabase'i başlatın ve migration'ları temiz bir yerel veritabanına uygulayın:

```bash
pnpm dlx supabase start
pnpm dlx supabase db reset
```

Ardından kalite kontrollerini çalıştırın:

```bash
pnpm typecheck
pnpm lint
pnpm build
```

Notlar:

- Repoda otomatik test komutu veya test paketi yoktur. Production öncesi manuel
  kritik akış testi zorunludur.
- Mevcut repoda ESLint config bulunmadığı için `pnpm lint` etkileşimli config
  sorusuna düşer ve non-interactive çalışmada başarısız olur. Sorun giderme
  belgesindeki doğrulanmış notlara bakın; lint altyapısı ayrı PR gerektirir.
- Mobil paketin `build` script'i yoktur; kök `pnpm build` yalnız build script'i
  tanımlı workspace paketlerini çalıştırır. Mobil uygulama EAS ile doğrulanır.

## 4. Deploy sırası

Önerilen güvenli sıra:

1. Değişiklikleri feature branch'te tamamlayın.
2. `pnpm install --frozen-lockfile`, typecheck, lint ve web/panel build çalıştırın.
3. Supabase migration'larını yerelde temiz veritabanında test edin.
4. PR açın ve preview deploy'ları doğrulayın.
5. Geriye dönük uyumlu veritabanı migration'larını production'a uygulayın.
6. Edge Functions değiştiyse ilgili function'ları yayınlayın.
7. PR'ı onayla `main`e birleştirin; Vercel Git entegrasyonu web/panel deploy'unu
   otomatik başlatır.
8. Production web ve panel smoke testlerini tamamlayın.
9. Mobil değişiklik varsa EAS preview build ile test edin; ardından production
   build ve mağaza gönderimini ayrı onayla yapın.

Migration ile uygulama kodu birbirine bağımlıysa expand/migrate/contract
yaklaşımı kullanın: önce eski ve yeni kodla uyumlu şema, sonra uygulama, en son
eski alanların temizliği. Yıkıcı migration için bakım penceresi ve geri dönüş
planı **doğrulanmalı**.

## 5. Production smoke test

Her release sonrası en az şunları kontrol edin:

### Web

- `https://yaratakibi.com` ve `https://www.yaratakibi.com` açılıyor.
- Giriş ve şifre sıfırlama ekranları yükleniyor.
- Ücretsiz değerlendirme formu açılıyor ve yetkisiz veri göstermiyor.
- Blog, sitemap ve robots endpoint'leri yanıt veriyor.

### Panel

- `https://panel.yaratakibi.com` açılıyor.
- Yetkisiz kullanıcı yönetim ekranlarını göremiyor.
- Admin/hemşire giriş ve rol yönlendirmeleri doğru.
- Hasta görselleri yalnız yetkili kullanıcıya gösteriliyor.

### Supabase

- Auth, Storage ve Edge Functions hata oranları kontrol edildi.
- Yeni migration'lar production migration geçmişinde görünüyor.
- RLS politikaları anonim ve farklı rol senaryolarında doğrulandı.
- `SUPABASE_SERVICE_ROLE_KEY` istemci bundle veya loglarında görünmüyor.

### Mobil

- Kayıt/giriş, değerlendirme, fotoğraf seçimi ve mesajlaşma akışları test edildi.
- Kamera ve galeri izin metinleri iOS/Android'de gösteriliyor.
- Preview/production build doğru Supabase ortamına bağlanıyor.

## 6. Geri dönüş

- Vercel: önceki başarılı deployment'a yönlendirme/rollback işlemi üretim
  değişikliğidir ve açık onayla yapılmalıdır.
- Supabase: migration rollback script'leri repoda yoktur. Yıkıcı değişiklikten
  önce backup/PITR kapsamı ve manuel geri alma SQL'i **doğrulanmalı**.
- EAS: mağaza binary rollback'i yoktur; önceki sürüm mağazada yeniden
  yayınlanabilir veya uygun değişiklikler EAS Update ile geri alınabilir. EAS
  Update bu repoda henüz tam yapılandırılmış görünmediği için kullanımı
  **doğrulanmalı**.
