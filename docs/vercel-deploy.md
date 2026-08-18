# Vercel deploy süreci

## Mevcut proje eşleşmesi

Salt okunur Vercel CLI sorgusunda doğrulanan production projeleri:

| Vercel projesi | Proje ID | Root Directory | Framework | Node.js |
| --- | --- | --- | --- | --- |
| `saran-web` | `prj_1jRzKJWgtJX2ZSAZdIoj1tGUkILv` | `apps/web` | Next.js | `24.x` |
| `saran-panel` | `prj_RbLc71si2prNuJlN8LsTKDQjHF2S` | `apps/panel` | Next.js | `24.x` |

Takım scope'u: `fatih-durmazs-projects`.

Doğrulanan production adresleri:

- `saran-web`: Vercel production URL'si
  `saran-web-fatih-durmazs-projects.vercel.app`
- `saran-panel`: `panel.yaratakibi.com`

`yaratakibi.com` ve `www.yaratakibi.com` DNS kayıtları Vercel hedeflerine gider
ve canlıda yanıt verir. Bu domainlerin Vercel projesindeki alias sahipliği deploy
öncesi `vercel domains ls` veya panel üzerinden ayrıca **doğrulanmalı**.

## Kimlik doğrulama

Sunucudaki Vercel erişimi `VERCEL_TOKEN` ortam değişkenini kullanır. Token
değerini komut satırına düz metin olarak yazmayın, loglamayın veya repoya
eklemeyin.

```bash
vercel whoami --token "$VERCEL_TOKEN"
vercel project ls \
  --scope fatih-durmazs-projects \
  --token "$VERCEL_TOKEN"
```

## Otomatik production deploy

Normal akış GitHub PR ve `main` dalı üzerinden yürür:

1. Feature branch'i GitHub'a gönderin.
2. PR açın ve iki Vercel preview durumunu kontrol edin.
3. Preview URL'lerinde web/panel smoke testlerini çalıştırın.
4. PR onaylandıktan sonra `main`e merge edin.
5. Vercel Git entegrasyonu etkilenen projeyi otomatik yayınlar.

Monorepo değişikliği bir projeyi etkilemiyorsa Vercel o projeyi `Canceled` veya
`Skipped - Not affected` olarak gösterebilir. Bu tek başına build hatası değildir.

Production deploy'u CLI ile manuel tetiklemek normal akış değildir ve açık onay
gerektirir. Zorunlu durumda ilgili app dizini ve proje eşleşmesi yeniden
doğrulanmalıdır.

## Deploy durumunu okuma

```bash
vercel ls saran-web \
  --scope fatih-durmazs-projects \
  --token "$VERCEL_TOKEN"

vercel ls saran-panel \
  --scope fatih-durmazs-projects \
  --token "$VERCEL_TOKEN"
```

Belirli deployment'ı incelemek:

```bash
vercel inspect <DEPLOYMENT_URL> \
  --scope fatih-durmazs-projects \
  --token "$VERCEL_TOKEN"
```

Hatalı build logu:

```bash
vercel inspect <DEPLOYMENT_URL> --logs \
  --scope fatih-durmazs-projects \
  --token "$VERCEL_TOKEN"
```

Log paylaşırken token, environment value, kullanıcı verisi ve sağlık verisini
ayıklayın.

## Build ayarları

Vercel'de doğrulanan ayarlar:

- Framework Preset: Next.js
- Install Command: otomatik algılama
- Build Command: framework varsayılanı (`next build`)
- Output Directory: Next.js varsayılanı
- Root Directory: web için `apps/web`, panel için `apps/panel`

pnpm workspace bağımlılıklarının app root'undan doğru kurulması Vercel'in
monorepo algılamasına bağlıdır. Root Directory veya install/build ayarını
değiştirmeden önce iki proje için preview deploy ile doğrulayın.

## Vercel ortam değişkenleri

Her iki projede Preview ve Production için doğrulanan adlar:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Değerleri görmek veya belgelemek yasaktır. Development environment'ta aynı
değişkenlerin tanımlı olup olmadığı **doğrulanmalı**.

Salt okunur listeleme:

```bash
# Komut proje ile linklenmiş bir çalışma dizininde çalıştırılır.
vercel env ls \
  --scope fatih-durmazs-projects \
  --token "$VERCEL_TOKEN"
```

## Domain ve release doğrulama

```bash
curl --fail --silent --show-error --head https://yaratakibi.com
curl --fail --silent --show-error --head https://www.yaratakibi.com
curl --fail --silent --show-error --head https://panel.yaratakibi.com
```

HTTP 200/redirect yeterli değildir. Giriş, Supabase bağlantısı ve rol bazlı
yetkilendirme için uygulama smoke testi de yapılmalıdır.
