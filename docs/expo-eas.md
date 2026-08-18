# Expo / EAS build ve yayın süreci

## Mevcut mobil yapı

- App adı: Yara Takibi
- Expo slug: `saran`
- Expo SDK: 56
- React Native: 0.85
- Router: Expo Router
- iOS bundle identifier: `com.yaratakibi.app`
- Android package: `com.yaratakibi.app`
- EAS CLI şartı: `>=13.0.0`
- App version source: remote

`apps/mobile/eas.json` profilleri:

| Profil | Dağıtım | Kanal | Not |
| --- | --- | --- | --- |
| `development` | internal | tanımlı değil | development client üretir |
| `preview` | internal | `preview` | iç test build'i |
| `production` | store varsayılanı | `production` | build numarasını otomatik artırır |

`submit.production` tanımlıdır ancak App Store Connect ve Google Play credential
yapısı repodan doğrulanamaz; mağaza hesapları ve yetkiler **doğrulanmalı**.

## Güvenlik notu

Mevcut `eas.json`, public Supabase değişkenlerini preview ve production profilinde
değerleriyle birlikte içerir. Bu anahtarlar istemciye gömülen anon/public
değişkenlerdir; yine de değerleri bu belgede tekrar edilmez.

Daha temiz operasyon için değerlerin EAS Environment Variables'a taşınması ve
`eas.json` içinde yalnız ad/ortam ilişkisinin bırakılması önerilir. Bu bir config
değişikliğidir ve ayrı PR ile yapılmalıdır.

## 1. Ön koşullar

```bash
cd apps/mobile
npx eas-cli@latest --version
npx eas-cli@latest login
```

Production öncesi doğrulanması gerekenler:

- Expo organizasyonu ve proje sahipliği
- `app.json` içinde EAS `projectId` gerekip gerekmediği
- Apple Developer ve App Store Connect erişimi
- Google Play Console erişimi ve service account
- iOS distribution certificate/provisioning profile
- Android upload/app-signing key sahipliği ve yedeği
- KVKK, gizlilik politikası, mağaza veri güvenliği formları

## 2. Yerel geliştirme

Monorepo kökünden:

```bash
pnpm install --frozen-lockfile
pnpm mobile
```

Alternatif olarak mobil dizininden:

```bash
cd apps/mobile
pnpm dev
```

Expo public değişkenlerinin yerel ortamda tanımlı olduğundan emin olun. Değerleri
terminal/log çıktısında paylaşmayın.

## 3. Development build

Native modül veya development client gerektiğinde:

```bash
cd apps/mobile
npx eas-cli@latest build --platform ios --profile development
npx eas-cli@latest build --platform android --profile development
```

Development profilinde kanal tanımlı değildir. Test dağıtımı ve güncelleme
kanalı davranışı kullanılmadan önce **doğrulanmalı**.

## 4. Preview build

Her iki platform için iç dağıtım:

```bash
cd apps/mobile
npx eas-cli@latest build --platform all --profile preview
```

Preview kabul kriterleri:

- Build doğru Supabase ortamına bağlanıyor.
- Kamera/galeri izinleri ve fotoğraf yükleme çalışıyor.
- Auth deep-link ve şifre sıfırlama akışı çalışıyor.
- Hasta, hemşire ve admin erişim sınırları ihlal edilmiyor.
- Production sağlık verisi preview ortamına taşınmıyor.

Preview ve production'ın mevcut config'te aynı Supabase hedefine bağlanıp
bağlanmadığı değer yazmadan platform üzerinden **doğrulanmalı**. Ayrı staging
Supabase projesi yoksa bunun risk kabulü kayıt altına alınmalıdır.

## 5. Production build

Production build mağazaya gönderilebilir binary üretir ve ayrıca onay
gerektirmelidir:

```bash
cd apps/mobile
npx eas-cli@latest build --platform ios --profile production
npx eas-cli@latest build --platform android --profile production
```

Tek komutla her iki platform:

```bash
npx eas-cli@latest build --platform all --profile production
```

Build öncesi:

- Temiz git durumu ve doğru commit SHA
- Production ortam değişkenleri
- Remote app version/build number
- Release notu ve değişiklik kapsamı
- Mağaza görselleri, açıklamalar ve gizlilik beyanları
- Kritik akışların preview kabulü

## 6. Mağazaya gönderim

Son başarılı build'i gönderme:

```bash
cd apps/mobile
npx eas-cli@latest submit --platform ios --profile production --latest
npx eas-cli@latest submit --platform android --profile production --latest
```

`--auto-submit` build ile gönderimi birleştirir; yanlış binary gönderme riskini
artırdığı için süreç olgunlaşana kadar ayrı build ve submit adımları tercih
edilmelidir.

Mağaza track/TestFlight grubu, review notları ve production rollout yüzdesi
repoda tanımlı değildir; her release öncesi **doğrulanmalı**.

## 7. EAS Update

`eas.json` kanal adları içeriyor, ancak `app.json` içinde EAS Update URL/project
bağlantısı görünmüyor. OTA update yayınlamadan önce `eas update:configure`
çıktısının yaratacağı config değişiklikleri ayrı PR ile incelenmelidir.

Yapılandırma tamamlanmadan aşağıdaki komut çalıştırılmamalıdır:

```bash
npx eas-cli@latest update --channel production --environment production \
  --message "<RELEASE_MESSAGE>"
```

Native dependency, permission veya app config değişiklikleri OTA ile
yayınlanamaz; yeni binary gerektirir.

## 8. Build gözlemi ve sorun giderme

```bash
npx eas-cli@latest build:list
npx eas-cli@latest build:view <BUILD_ID>
npx eas-cli@latest build:inspect --help
```

Credential, signing veya environment hatasında log paylaşmadan önce secret ve
kullanıcı verisini ayıklayın. Signing key/certificate yenileme işlemi açık onay ve
yedek doğrulaması gerektirir.
