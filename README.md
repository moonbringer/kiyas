# Banka Karşılaştırma Panosu (Solo)

15 geleneksel ve 5 dijital bankanın konsolide olmayan (solo) finansallarını çeyreklik karşılaştıran statik pano.

- **Bankalar karşılaştırması:** çeyrek seçimi, çoklu banka seçimi, satır seçimi (hazır görünümler + arama), açılır kırılımlar, büyüme radarı ve otomatik öne çıkanlar.
- **Tek banka · dönemler:** seçilen bankanın tüm kalemlerinin Eyl-24 – Eyl-26 seyri.

## Dosyalar
| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Sayfanın kendisi |
| `banks.json` | Tüm rakamlar ve 3/6/12 aylık değişimler (hesaplama kodu dosyanın `meta` alanında) |
| `d3.min.js` | Grafik kütüphanesi (D3 v7, ISC lisansı) |

## Veri
Kaynak: TBB Veri Sistemi – "TFRS9-SOLO Bankalarca kamuya açıklanacak finansal tablolar" (Eyl-24 – Haz-26). Eylül 2026 TBB'de henüz olmadığı için 19 bankanın kendi 30.09.2026 solo raporlarından (KAP eki / yatırımcı ilişkileri PDF'i) derlendi; TOM Katılım'ın Eylül raporuna ulaşılamadı. TOM Katılım ve Hayat Finans'ın diğer dönemleri de kendi solo raporlarından. Son dönem: Eylül 2026.

## Güncelleme
Yeni çeyrek geldiğinde yalnızca `banks.json` dosyasını aynı adla yeniden yükleyin; sayfa kendiliğinden yeni dönemi gösterir.
