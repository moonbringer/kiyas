# Banka Karşılaştırma Panosu (Solo)

15 geleneksel ve 5 dijital bankanın konsolide olmayan (solo) finansallarını çeyreklik karşılaştıran statik pano.

- **Bankalar karşılaştırması:** çeyrek seçimi, çoklu banka seçimi, satır seçimi (hazır görünümler + arama), açılır kırılımlar, büyüme radarı ve otomatik öne çıkanlar.
- **Tek banka · dönemler:** seçilen bankanın tüm kalemlerinin Eyl-24 – Haz-26 seyri.

## Dosyalar
| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Sayfanın kendisi |
| `banks.json` | Tüm rakamlar ve 3/6/12 aylık değişimler (hesaplama kodu dosyanın `meta` alanında) |
| `d3.min.js` | Grafik kütüphanesi (D3 v7, ISC lisansı) |

## Veri
Kaynak: TBB Veri Sistemi – "TFRS9-SOLO Bankalarca kamuya açıklanacak finansal tablolar"; TOM Katılım ve Hayat Finans için KAP'taki 30.06.2026 solo raporları. Son dönem: Haziran 2026.

## Güncelleme
Yeni çeyrek geldiğinde yalnızca `banks.json` dosyasını aynı adla yeniden yükleyin; sayfa kendiliğinden yeni dönemi gösterir.
