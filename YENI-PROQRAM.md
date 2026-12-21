# Sayta yeni proqram əlavə etmək

Hər proqramın öz qovluğu var. Qovluğun içində həmişə eyni 2 fayl olur:

```
proqram-adi/
  icon.png       (512x512 ikon)
  privacy.html   (məxfilik siyasəti)
```

1. Qovluq adı yalnız kiçik latın hərfləri, rəqəm və `-` olsun (ö, ə, ş, boşluq olmasın).
2. `apps.json` faylına yeni blok əlavə edin:

```json
  {
    "type": "app",
    "folder": "proqram-adi",
    "name": "Proqramın adı",
    "about": "Bir cümləlik təsvir.",
    "play": ""
  }
```

- `type`: oyun üçün `"game"`, digər proqramlar üçün `"app"`.
- `play`: Google Play linki. Proqram hələ çıxmayıbsa boş saxlayın, "coming soon" yazılacaq.
- Bloklar arasında vergül olmalıdır.

3. Play Console üçün privacy linki: `https://khazristudio.github.io/proqram-adi/privacy.html`

Ana səhifəyə (`index.html`) toxunmaq lazım deyil.
