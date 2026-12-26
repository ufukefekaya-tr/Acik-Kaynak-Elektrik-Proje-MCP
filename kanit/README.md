# Dosya ve MCP doğrulaması

26 Aralık 2026 · Linux x86_64 · [Örneklere dön](../README.md) · [Sayfa bazında iletiler ve malzeme listesi](mcp-sonuclari.json)

Üç sunucu da standart giriş ve çıkış üzerinden başlatıldı. MCP oturumu kuruldu ve araç listeleri okundu. Araç sayısı, sunucunun bu ayarlarda sunduğu listedir. Aşağıda yalnızca çağrılan işlevlerin sonucu yer alıyor.

## OpenECraft 0.1.7

[Linux MCPB paketi](https://github.com/nilres/OpenECraft/releases/tag/v0.1.7) içindeki CLI kullanıldı. Paketin SHA-256 değeri sürüm kaydıyla eşleşti.

```text
5a909f70ec5a9a4eb06825bde58346cb63ba3f0ec2ba107a033d303cd3d9f436  OpenECraft-MCP-0.1.7-linux-x86_64.mcpb
```

Sunucu 54 araç bildirdi. Her örnek için `open_project` aracına `{"path":"AG_Ana_Dagitim.oec"}` biçiminde dosya adı gönderildi. `list_pages` ve `check` boş parametrelerle çağrıldı. Kopyaların SHA-256 değerleri depodaki girişlerle eşleşti.

| Dosya | Sayfa | Cihaz | Hata | Uyarı | Bilgi | PDF sayfası |
|---|---:|---:|---:|---:|---:|---:|
| AG_Ana_Dagitim | 21 | 59 | 0 | 7 | 65 | 21 |
| Konveyor | 8 | 16 | 0 | 1 | 2 | 8 |
| Kumanda | 2 | 2 | 0 | 0 | 2 | — |
| Ofis_Kat_Plani | 24 | 30 | 0 | 14 | 8 | 24 |
| Yildiz_Ucgen | 8 | 14 | 0 | 0 | 4 | 8 |

**22 uyarının tamamı okunabilirlik denetiminden geldi.** Örneğin AG projesinde 4.1 numaralı çizim sayfasında D5-L1 yazısı 44 numaralı hattın üzerine geliyor. Uyarılar özgün dosyalarda bırakıldı. Cihaz sayısı yazılımın `devices` alanıdır. Bir cihazın birden çok sembolü olabilir.

Dört hazır PDF'nin sayfa sayısı `pdfinfo` ile okundu ve her biri ilgili projenin sayfa sayısıyla eşleşti. Toplam 61 PDF sayfası var. Bu kontrolde PDF'ler yeniden üretilmedi.

## UekMotor.qet

1. [QElectroTech MCP](https://github.com/qelectrotech/qelectrotech-source-mirror/tree/f5701314603653bd61363cda1cc9f4c0608ca297/misc/qet-mcp) 43 araç bildirdi. `qet_project_info`, `qet_elements` ve `qet_conductors` çağrılarına `path` alanında aynı QET dosyasının tam yolu verildi. Bir sayfa, iki eleman ve üç iletken okundu.
2. [jolinjo MCP](https://github.com/jolinjo/qet-mcp/tree/e4c66c3fbea71dc9b4ea31beeb92ddc3966260bc) 39 araç bildirdi. `qet_open_project` çağrısına dosyanın tam yolu verildi. Aynı oturumda `qet_generate_bom` boş parametrelerle çağrıldı. [İki kalemlik malzeme listesi](UekMotor_BOM.csv) bir adet -M1 motor ve bir adet -Q1 devre kesici içeriyor. JSON'da özgün etiketler korunuyor.

## Bütünlük ve sınırlar

Depo kökünde Linux ile `sha256sum -c kanit/SHA256SUMS` komutunu çalıştırın. Windows PowerShell'de örneğin `Get-FileHash .\ornekler\UekMotor.qet -Algorithm SHA256` çıktısını [listedeki](SHA256SUMS) satırla karşılaştırın. Metin dosyalarında satır sonu dönüşümü özeti değiştirir.

Codex CLI kayıt komutları ayrı bir deneme dizininde sınandı. Windows, Claude Desktop ve ChatGPT Desktop arayüzleri bu koşuda çalıştırılmadı. MCP dosya okuma testleri doğrudan sunucularla yapıldı. Bu testler saha, güvenlik, devreye alma veya proje onayı sağlamaz.
