<picture>
  <source media="(prefers-color-scheme: dark)" srcset="lockup/mintloaf-dark.svg">
  <img src="lockup/mintloaf.svg" width="360" alt="Mintloaf">
</picture>

# Mintloaf art

Mintloaf logosunun tek kaynağı. Diğer depolar ve sayfalar kopya tutmaz, buradaki adresleri kullanır.

| Klasör | İçerik | Açık zemin | Koyu zemin |
| --- | --- | --- | --- |
| `icon/` | Yalnız yaprak | `mintloaf` | `mintloaf` |
| `logo/` | Yalnız yazı | `mintloaf` | `mintloaf-dark` |
| `lockup/` | Yaprak ve yazı birlikte | `mintloaf` | `mintloaf-dark` |

Her dosya üç biçimde bulunur: `.svg` (web ve README), `.png` (saydam zemin), `.jpg` (beyaz ya da koyu zemin).

`icon/mintloaf-square` köşeleri dolu, kare ikondur. Profil resmi ve uygulama mağazası gibi köşeyi kendisi yuvarlayan yerlerde kullanılır. `icon/mintloaf-light` açık kutulu ikondur; yeşil kutunun uymadığı koyu zeminler içindir.

## Adresler

```text
https://raw.githubusercontent.com/mintloaf/art/master/icon/mintloaf.svg
https://raw.githubusercontent.com/mintloaf/art/master/logo/mintloaf.svg
https://raw.githubusercontent.com/mintloaf/art/master/lockup/mintloaf.svg
```

README içinde, açık ve koyu temaya uyan hali:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mintloaf/art/master/lockup/mintloaf-dark.svg">
  <img src="https://raw.githubusercontent.com/mintloaf/art/master/lockup/mintloaf.svg" width="360" alt="Mintloaf">
</picture>
```

Dosya adları ve yerleri değişmez; değişirse onları kullanan sayfalarda logo kaybolur.

## Renkler ve yazı

| Renk | Kod |
| --- | --- |
| Yeşil, açık zeminde yazı | `#26804A` |
| Açık yeşil, koyu zeminde yazı | `#BCE8A6` |
| Yaprak | `#F6FDEB` → `#BCE8A6` |
| Yaprağın zemini | `#55B873` → `#26804A` |

Yazı [Figtree](https://github.com/erikdkennedy/figtree) SemiBold ile çizildi (SIL Open Font License). Harfler çizime çevrildi, font gerekmez.

## Kullanım hakkı

Logo ve simge Mintloaf'a aittir. Depo herkese açık olsa da izinsiz kullanılamaz.
