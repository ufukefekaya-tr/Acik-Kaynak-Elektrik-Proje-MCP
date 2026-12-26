# Açık kaynak elektrik projeleri ve MCP

OpenECraft ile bir panonun tek hat şemasını, yerleşimini ve malzeme listesini aynı projede inceleyin. QElectroTech ile bir motor devresindeki elemanları ve bağlantıları dosyadan okuyun. Türkçe kurulum adımları, düzenlenebilir örnekler ve test sonuçları bu depoda.

**[21 sayfalık örnek PDF](ornekler/AG_Ana_Dagitim.pdf) · [Düzenlenebilir proje](ornekler/AG_Ana_Dagitim.oec) · [MCP kurulumu](kurulum/README.md) · [Test sonuçları](kanit/README.md)**

## İlk projeyi tarayıcıda açın

1. GitHub’da **Code → Download ZIP** seçin ve arşivi çıkarın. Tek dosya indiriyorsanız dosya sayfasındaki **Download raw file** düğmesini kullanın.
2. [OpenECraft tarayıcı editörünü](https://editor.openecraft.org/) açın. Proje açma menüsünden `ornekler/AG_Ana_Dagitim.oec` dosyasını seçin.
3. [Tek hat şemasını](ornekler/AG_tek_hat_s3.png) ve [pano yerleşimini](ornekler/AG_pano_s15.png) aynı projenin PDF çıktısında 3. ve 15. sayfalarda karşılaştırın. Malzeme listesi 17. sayfada başlıyor.
4. Değişiklikleri ayrı adla kaydedin. Tarayıcı sürümü kaydettiğiniz dosyayı indirir. İlk inceleme için yapay zekâ hesabı gerekmez.

[![OpenECraft hazır AG projesinin 3. sayfası, 400 V tek hat çizimi](ornekler/AG_tek_hat_s3.png)](ornekler/AG_Ana_Dagitim.pdf)

*OpenECraft ekibinin hazır endüstriyel dağıtım örneği. Fiyatlar, cihazlar ve yerleşim eğitim amaçlıdır.*

## Örnek dosyalar

| Proje | Düzenle | Görüntüle | İncelenecek bölüm |
|---|---|---|---|
| AG ana dağıtım | [OEC](ornekler/AG_Ana_Dagitim.oec) | [PDF](ornekler/AG_Ana_Dagitim.pdf) | 400 V dağıtım, pano ve malzeme listesi |
| Yıldız-üçgen | [OEC](ornekler/Yildiz_Ucgen.oec) | [PDF](ornekler/Yildiz_Ucgen.pdf) | Motor yol verme örneği, 8 sayfa |
| Konveyör | [OEC](ornekler/Konveyor.oec) | [PDF](ornekler/Konveyor.pdf) | Giriş ve çıkışlar s. 4, malzeme s. 5, klemens s. 6, montaj s. 8 |
| Ofis kat planı | [OEC](ornekler/Ofis_Kat_Plani.oec) | [PDF](ornekler/Ofis_Kat_Plani.pdf) | Tesisat planları s. 23–24 |
| Kumanda | [OEC](ornekler/Kumanda.oec) | — | P01 sayfasında S1 butonu, K1 bobini ve üç bağlantı |
| Üç fazlı motor | [QET](ornekler/UekMotor.qet) | [Malzeme listesi](kanit/UekMotor_BOM.csv) | Q1 şalter ve M1 motor arasında üç iletken |

İlk dört proje [OpenECraft 0.1.6](https://github.com/nilres/OpenECraft/releases/tag/v0.1.6) ile gelen hazır örneklerin MCP üzerinden kaydedilmiş kopyalarıdır. Kumanda örneği MCP ile oluşturuldu. Motor örneği jolinjo sunucusu ile oluşturuldu ve iki farklı sunucuyla yeniden okundu.

> **Kapsam** — Dosyalar eğitim ve yazılım incelemesi içindir. Motor örneğinde besleme ve koruma iletkeni (PE) eksik. Yazılım denetimi saha güvenliğini veya imalata uygunluğu kanıtlamaz. Projeleri doğrudan uygulamayın veya enerjilendirmeyin.

## Yapay zekâ ile dosya inceleme

MCP, yapay zekâ istemcisinin bilgisayarınızdaki mühendislik yazılımına belirli araç çağrıları göndermesini sağlar. Örnekleri ayrı bir çalışma klasörüne kopyalayın. İlk denemede yalnızca okuma isteyin.

### OpenECraft

[Kaynak kodu](https://github.com/nilres/OpenECraft) · [Kurulum paketleri](https://github.com/nilres/OpenECraft/releases) · [Komut satırı kılavuzu](https://github.com/nilres/OpenECraft/blob/master/docs/command-line.md)

Windows kurulumunda komut satırı ve MCP bileşenini seçin. Yerel sunucuyu istemci `openecraft-cli mcp` komutuyla başlatır. Tarayıcı editörünü açmak bu komutu yüklemez. Claude Desktop için hazır MCPB paketi de bulunur.

> Konveyor.oec dosyasını aç. Sayfaları sırala ve klemens listesinin hangi sayfada olduğunu bildir. Hiçbir dosyayı değiştirme.

### QElectroTech

[QElectroTech](https://qelectrotech.org/) masaüstü uygulamasında `UekMotor.qet` dosyasını açabilirsiniz. Yerel MCP için iki ayrı seçenek var.

| Sunucu | Başlatma | İlk deneme |
|---|---|---|
| [QElectroTech kaynak ağacındaki MCP](https://github.com/qelectrotech/qelectrotech-source-mirror/tree/master/misc/qet-mcp) | Python 3.9+ ile `misc/qet-mcp/qet_mcp.py` | `qet_project_info` ile 1 sayfa, 2 eleman ve 3 iletken |
| [jolinjo/qet-mcp](https://github.com/jolinjo/qet-mcp) | Kendi deposundan Python ile `server.py` | `qet_open_project` ve ardından `qet_generate_bom` ile 2 kalem |

Önce QElectroTech kaynak ağacındaki sunucuyla başlayın. jolinjo ayrı bir geliştirici projesidir. Kodunu bu pakete eklemedik. İki sunucuyu aynı anda bağlamak gerekmiyor.

**[Claude Desktop, ChatGPT Desktop ve Codex kurulum adımları](kurulum/README.md)** · [Claude yapılandırma örneği](kurulum/claude-ornek.json) · [Codex yapılandırma örneği](kurulum/codex-ornek.toml)

## Kaynaklar ve koşullar

[Dosya kökenleri ve lisanslar](lisanslar/README.md) · [Örneklerin kontrol sonuçları](kanit/README.md) · [Dosya bütünlüğü](kanit/SHA256SUMS)

[Hızlı başlangıç](ornekler/BENI_OKU.txt) · [Çizimleri inceleme sırası](ornekler/OKU.txt)
