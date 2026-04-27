# Kişisel sayfa (Hakkımda)

Statik bir **kişisel tanıtım sayfası**: üst menü, hakkımda metni, kısa bilgi tablosu ve sosyal bağlantılar. Arayüz Türkçe; HTML, CSS ve küçük bir JavaScript parçası kullanılıyor.

## Özellikler

- **Duyarlı (responsive) düzen** — dar ekranlarda menü ve içerik düzeni uyarlanır.
- **Açık / karanlık tema** — navbar sağında switch; tema `localStorage` anahtarı `theme` (`light` / `dark`) ile saklanır, sayfa yenilense de korunur.
- **CSS değişkenleri** — renkler ve gölgeler `:root` ile `html[data-theme="dark"]` üzerinden yönetilir.
- **Erişilebilirlik** — menü ve bölümlerde uygun `aria-*` kullanımı; tema için `label` + `checkbox` ve güncellenen `aria-label`.

## Dosya yapısı

| Dosya / klasör | Açıklama |
|----------------|----------|
| `index.html` | Sayfa yapısı, tema script’leri |
| `style.css` | Tüm stiller ve tema değişkenleri |
| `resimler/` | Profil fotoğrafı vb. (ör. `hakkımda_foto.jpeg` — `index.html` içindeki yola göre) |
| `.vscode/settings.json` | İsteğe bağlı editör ayarları |

> Projeye yeni dosya veya klasör eklediğinde bu tabloyu **gerekirse** güncellemen yeterli.

## Çalıştırma

Derleme veya paket yöneticisi gerekmez. `index.html` dosyasını tarayıcıda açman yeterli:

- Dosyaya çift tıklayarak, veya
- VS Code / Cursor içinde “Live Preview” / basit bir statik sunucu ile

## Tema notları

- İlk yüklemede tercih yoksa varsayılan **açık** temadır.
- `head` içindeki kısa script, sayfa çizilmeden önce `localStorage` okuyarak `html` öğesine `data-theme="dark"` verir; böylece tema geçişi titremeden uygulanır.

## Güncelleme (README)

Projeye önemli bir özellik, bağımlılık veya klasör eklendiğinde bu dosyayı **gerekirse** güncelle: özellik listesi, dosya tablosu veya çalıştırma adımları değiştiyse birkaç cümle eklemen yeterli.

---

© 2026 — Kişisel öğrenme / portföy sayfası.
