# Sorun giderme

Önce sorunun hangi yüzeyde olduğunu ayırın: kurulum, Turborepo, Next.js/Vercel,
Supabase, Expo/EAS veya domain. Secret ve sağlık verisini loglara kopyalamayın.

## Hızlı teşhis

```bash
node --version
pnpm --version
pnpm install --frozen-lockfile
pnpm typecheck
pnpm lint
pnpm build
git status --short
```

Beklenen pnpm sürümü `10.22.0`dır. Farklı paket yöneticisi veya lockfile
değişikliği bağımlılık ağacını bozabilir.

## `pnpm` bulunamıyor

```bash
npm install --global pnpm@10.22.0
pnpm --version
```

Kurumsal/CI ortamında global kurulum yerine onaylı paket yöneticisi bootstrap
yöntemi kullanılabilir; yöntem **doğrulanmalı**.

## Expo/Metro modül çözümleme hataları

Repo `.npmrc` içinde `node-linker=hoisted`, React/Expo public hoist ve
`shamefully-hoist=true` kullanır. Şunları kontrol edin:

```bash
pnpm --version
pnpm install --frozen-lockfile
pnpm --filter @saran/mobile typecheck
```

Başka paket yöneticisiyle üretilmiş `node_modules` varsa temiz kurulum gerekebilir.
`pnpm clean` kökte `node_modules`u siler; yerel ve geri üretilebilir bir işlem olsa
da çalıştırmadan önce açık geliştirme süreçlerini durdurun.

Metro cache şüphesinde:

```bash
pnpm --filter @saran/mobile exec expo start --clear
```

## Workspace paketi bulunamıyor

Next config'lerinde şu paketler `transpilePackages` ile derlenir:

- `@saran/tokens`
- `@saran/shared`
- `@saran/supabase`

Kontroller:

```bash
pnpm install --frozen-lockfile
pnpm --filter @saran/shared typecheck
pnpm --filter @saran/supabase typecheck
pnpm --filter @saran/tokens typecheck
```

Vercel'de Root Directory'nin web için `apps/web`, panel için `apps/panel`
olduğunu kontrol edin. Root Directory veya install command değişikliği yapmayın;
önce preview deploy'da doğrulayın.

## Lint komutu etkileşimli soruya düşüyor

2026-08-18 doğrulamasında repoda ESLint config bulunmadığı görüldü:

- `apps/web` ve `apps/panel`, deprecated `next lint` komutunu çağırıyor.
- Next.js, ESLint config oluşturmak için etkileşimli soru açıyor.
- `apps/mobile`, config bulamayınca otomatik yapılandırma başlatıyor.
- Bu nedenle kök `pnpm lint` non-interactive çalışmada tamamlanmıyor.

Çözüm:

1. ESLint flat config seçimini ve ortak/uygulama bazlı kuralları belirleyin.
2. Next.js'in önerdiği doğrudan ESLint CLI geçişini ayrı PR olarak hazırlayın.
3. Mobil Expo lint config'ini aynı PR'da bilinçli biçimde ekleyin.
4. CI'da etkileşimsiz `pnpm lint` çalıştığını doğrulayın.

Lint'i sessizce atlamayın. Altyapı düzeltilene kadar typecheck ve production
build sonuçlarını ayrıca kaydedin.

## Supabase yerel ortamı başlamıyor

```bash
docker info
pnpm dlx supabase status
pnpm dlx supabase stop
pnpm dlx supabase start
```

Yerel portlar config'e göre API 54321, DB 54322, shadow DB 54320 ve Studio
54323'tür. Port çakışmasını işletim sistemi araçlarıyla kontrol edin.

`supabase db reset` yerel veriyi siler. Production bağlantısında çalıştırmayın.

## Migration production'a uygulanmıyor

```bash
pnpm dlx supabase link --project-ref <PROJECT_REF>
pnpm dlx supabase db push --linked --dry-run
```

- Project ref ve CLI hesabı doğru mu?
- Remote migration history ile yerel dosyalar uyumlu mu?
- DB parolası/bağlantısı geçerli mi?
- `--include-all` gereksinimi gerçekten history uzlaştırması mı?

History uyuşmazlığını zorla geçmeyin. Önce remote/yerel geçmişi ve backup'ı
doğrulayın.

## Edge Function 401/403

- İstemci geçerli access token gönderiyor mu?
- Function JWT doğrulaması bekliyor mu?
- `SUPABASE_URL`, `SUPABASE_ANON_KEY` ve server-only secret'lar tanımlı mı?
- RLS policy doğru rolü kapsıyor mu?
- Function içinde CORS başlıkları browser çağrısına izin veriyor mu?

`--no-verify-jwt` ile sorunu gizlemeyin. Anonim erişim tasarım gereksinimi açıkça
doğrulanmadan JWT kontrolünü kapatmayın.

## `notify-email` e-posta göndermiyor

Function, `RESEND_API_KEY` yoksa hata yerine bilerek `skipped` sonucu döndürür.

- `RESEND_API_KEY` secret adı tanımlı mı?
- `NOTIFY_FROM` gönderen adresi doğru mu?
- Gönderen domain Resend'de doğrulanmış mı?
- Function ve Resend logları kişisel veri göstermeden incelendi mi?

## Vercel deploy `Canceled` görünüyor

Monorepo'da etkilemeyen commit için Vercel deploy'u `Canceled` veya
`Skipped - Not affected` olabilir. GitHub commit status açıklamasını ve aynı
projenin son `Ready` production deploy'unu kontrol edin.

```bash
vercel ls saran-web --scope fatih-durmazs-projects --token "$VERCEL_TOKEN"
vercel ls saran-panel --scope fatih-durmazs-projects --token "$VERCEL_TOKEN"
```

## Vercel build hatası

```bash
vercel inspect <DEPLOYMENT_URL> --logs \
  --scope fatih-durmazs-projects \
  --token "$VERCEL_TOKEN"
```

Sık kontrol noktaları:

- doğru Root Directory
- pnpm lockfile ve workspace bağımlılıkları
- Preview/Production env adları
- TypeScript hatası
- Supabase URL/anon key eksikliği
- Node.js 24 uyumluluğu

Hatalı deployment'ı yeniden tetiklemeden önce asıl nedeni branch'te düzeltin.

## Uygulama açılıyor ama Supabase boş/bağlantısız

- İlgili yüzeyin public Supabase değişken adları tanımlı mı?
- Preview yanlışlıkla production veya tersi ortama mı bağlı?
- URL/anon key aynı Supabase projesine mi ait? Değerleri ekrana basmadan
  platform üzerinden karşılaştırın.
- Browser/network logunda CORS, auth veya RLS hatası var mı?

Public anon key istemcide görünür; güvenlik sınırı RLS politikalarıdır. Service
role key hiçbir istemci bundle'ında bulunmamalıdır.

## EAS build hatası

```bash
cd apps/mobile
npx eas-cli@latest build:list
npx eas-cli@latest build:view <BUILD_ID>
```

Kontrol edin:

- Expo hesabı ve proje eşleşmesi
- `com.yaratakibi.app` identifier/package sahipliği
- iOS/Android signing credential'ları
- EAS profil adı
- `EXPO_PUBLIC_*` değişkenlerinin seçilen ortamda bulunması
- Expo SDK 56 ve native dependency uyumu

Credential'ı otomatik yenilemeden veya signing key'i değiştirmeden önce açık
onay alın ve mevcut anahtarın yedeğini doğrulayın.

## Domain yanıt vermiyor

```bash
dig +short NS yaratakibi.com
dig +short CNAME www.yaratakibi.com
dig +short CNAME panel.yaratakibi.com
curl --head --location https://yaratakibi.com
curl --head --location https://panel.yaratakibi.com
```

Beklenen nameserver ve Vercel CNAME hedeflerini Cloudflare/Vercel panelleriyle
karşılaştırın. DNS, domain veya SSL ayarını teşhis tamamlanmadan değiştirmeyin.

## Olay kaydı için toplanacak bilgiler

- Etkilenen yüzey ve URL
- UTC ve yerel saat
- Commit SHA
- Deployment/build ID (token değil)
- Ortam: development/preview/production
- Tekrarlama adımları
- Kişisel veri ve secret ayıklanmış son anlamlı log satırları
- Son başarılı sürüm/deploy
