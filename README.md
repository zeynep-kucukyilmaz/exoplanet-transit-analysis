# Gezegen Avı: TrES-2b Geçiş Analizi

## Ne yaptım?
NASA'nın Kepler uzay teleskobunun herkese açık verilerini kullanarak, TrES-2b adlı ötegezegenin yıldızının önünden geçişlerini kendi bilgisayarımda analiz ettim ve gezegenin özelliklerini kendim hesapladım!

**Kullanılan veri:** Kepler teleskobu, KIC 11446443 (TrES-2), 1. çeyrek (2009), 1 dakikalık ölçümler

## Yöntem
İlk adım veriyi indirmek oldu. Bunu Python'daki lightkurve kütüphanesiyle, NASA'nın MAST arşivinden yaptım.

İkinci adım, elde ettiğim grafikteki gürültüleri temizlemekti. Bunu `remove_outliers` metodu ile yaptım. Burada sadece yukarı doğru sapan noktaları (kozmik ışınların yarattığı sahte parlaklık artışlarını) sildim. Aşağı doğru sapan noktaları silseydim, gezegenin geçişlerini de silmiş olurdum!

Üçüncü adım "katlama" (folding) oldu. Gezegenin 2,47 günlük yörünge süresini kullanarak 14 ayrı geçişi üst üste bindirdim. Böylece rastgele gürültü azaldı ve geçişin şekli netleşti.

Son olarak, bulduğum yörünge süresiyle Kepler'in 3. yasasını uygulayıp TrES-2b'nin yıldızına yaklaşık 5,4 milyon km uzaklıkta olduğunu hesapladım!

## Sonuçlar
![Katlanmış geçiş](katlanmis_gecis.png)

| | Benim bulduğum | Kayıtlardaki değer (yaklaşık) |
|---|---|---|
| Yörünge süresi | 2,5 gün | 2,47 gün |
| Işık azalması | %1,48 | ~%1,5 |
| Büyüklük | 13,3 Dünya yarıçapı | ~13 Dünya yarıçapı |
| Geçiş süresi | 2,4 saat | ~1,8 saat |
| Yıldıza uzaklık | 0,036 AU (~5,4 milyon km) | ~0,036 AU |

Geçiş süresi kayıtlardan biraz uzun çıktı, çünkü çukurun başlangıç ve bitiş noktalarını grafikten göz kararı okudum. Grafiği yakınlaştırınca ilk tahminim olan 4,8 saatten 2,4 saate indi. Daha hassas sonuç için çukura matematiksel bir model oturtmak gerekiyor.

## Ne öğrendim?
Kendi bilgisayarımdan, bizden 700 ışık yılından daha uzaktaki bir gezegene dair veriler toplayabildim. Bu beni gerçekten heyecanlandırdı! Bu süreçte verilerin nasıl indirildiğini, nasıl grafik oluşturup üzerinde değişiklik yapılabileceğini, gürültünün nasıl temizlendiğini ve ölçüm hassasiyetinin nasıl baktığına bağlı olarak değiştiğini öğrendim.
