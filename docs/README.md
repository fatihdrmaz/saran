# Operasyon ve deploy belgeleri

Bu klasör, Saran / Yara Takibi monorepo'sunun production ortamlarını kurmak,
yayınlamak ve işletmek için gereken runbook'ları içerir.

## Belgeler

- [Production kurulumu](./production-setup.md)
- [Vercel deploy süreci](./vercel-deploy.md)
- [Supabase deploy süreci](./supabase-deploy.md)
- [Expo / EAS build ve yayın süreci](./expo-eas.md)
- [Ortam değişkenleri](./environment-variables.md)
- [Sorun giderme](./troubleshooting.md)

## Doğrulama işareti

Belgelerde **Doğrulanmalı** olarak işaretlenen adımlar, repodan veya salt okunur
platform sorgularından kesin olarak çıkarılamayan operasyonel kararlardır. Bu
alanlar production işlemi öncesinde proje sahibiyle ve ilgili platform paneliyle
doğrulanmalıdır.

## Güvenlik

- Secret değerlerini repoya, issue'ya, PR'a veya build loguna yazmayın.
- `NEXT_PUBLIC_*` ve `EXPO_PUBLIC_*` değişkenlerinin istemci paketine gömüldüğünü
  kabul edin; bu adlarla özel anahtar saklamayın.
- `SUPABASE_SERVICE_ROLE_KEY`, `RESEND_API_KEY` ve ödeme sağlayıcısı secret'ları
  yalnız sunucu tarafında tutulmalıdır.
- Sağlık verisi özel nitelikli kişisel veridir. Production verisini yerel
  geliştirme, preview deploy veya ekran görüntülerine taşımayın.
