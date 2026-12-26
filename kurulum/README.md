# Yerel MCP kurulumu

[Örneklere dön](../README.md) · [Doğrulama kaydı](../kanit/README.md)

Önce bir sunucu seçin. Ardından aşağıdan kullandığınız istemcinin adımlarını izleyin. Sadece hazır çizimi inceleyecekseniz [OpenECraft editörü](https://editor.openecraft.org/) veya [QElectroTech](https://qelectrotech.org/) yeterlidir.

## 1. Örnekleri ayırın

Windows PowerShell örneklerinde `C:\MCP\ornekler` kullanılıyor. ZIP dosyasını çıkarın ve deponun ana dizininde PowerShell açın. Boş bir hedef klasör kullanın.

```powershell
New-Item -ItemType Directory -Path C:\MCP\ornekler -Force
Copy-Item .\ornekler\*.oec, .\ornekler\*.qet C:\MCP\ornekler\
```

Linux ve macOS'ta örnekleri kendi kullanıcı klasörünüzde ayrı bir dizine kopyalayın. Aşağıdaki yolları mutlak yollarla, `python` komutunu gerekirse `python3` ile değiştirin. İstemcinin dosya okuma ve yazma izinlerini gözden geçirin. Projeyi bir modelle paylaşmadan önce kullanım haklarını ve gizliliği kontrol edin.

## 2. Sunucuyu seçin

### OpenECraft

[0.1.7 sürümünden](https://github.com/nilres/OpenECraft/releases/tag/v0.1.7) işletim sisteminize uygun paketi alın. Windows kurulumunda CLI ve MCP bileşenini seçin. Kurulum dizinini not alın. Örnekteki `C:\MCP\OpenECraft\openecraft-cli.exe` yolunu bilgisayarınızdaki gerçek yolla değiştirin. PATH üzerinden erişilebiliyorsa aşağıdaki komutlar çalışır.

```powershell
Get-Command openecraft-cli
openecraft-cli help
```

İstemci `openecraft-cli mcp` komutunu kendisi çalıştırır. Elle başlatırsanız sunucu standart girişten istek bekler. Çıkmak için Ctrl+C kullanın. `OPENECRAFT_MCP_ROOT` değişkeni ile dosya işlemlerini örnek klasörüyle sınırlayın. [CLI ve MCP belgesi](https://github.com/nilres/OpenECraft/blob/master/docs/command-line.md)

### QElectroTech kaynak ağacındaki sunucu

[QET MCP kılavuzu](https://github.com/qelectrotech/qelectrotech-source-mirror/tree/master/misc/qet-mcp) · Python 3.9 veya üzeri, standart kütüphane. Aşağıdaki komutlar testte kullanılan tek dosyalık sunucuyu sabit sürümden alır. Çalıştırmadan önce indirdiğiniz dosyayı inceleyin.

```powershell
python --version
Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/qelectrotech/qelectrotech-source-mirror/f5701314603653bd61363cda1cc9f4c0608ca297/misc/qet-mcp/qet_mcp.py' -OutFile 'C:\MCP\qet_mcp.py'
python C:\MCP\qet_mcp.py --list
```

`QET_MCP_WORKSPACE` örnek klasörünü göstermeli. XML üzerinden proje, eleman ve iletken okumak için masaüstü uygulamasını başlatmanız gerekmez. Dışa aktarma için uyumlu bir QElectroTech sürümü ve gerekiyorsa `QET_BINARY` ayarı gerekir. Betikle düzenleme için uyumlu sürüm ve `QET_ENABLE_SCRIPTING=1` gerekir. Örnek ayarlarda bu izin kapalıdır.

### Alternatif QET sunucusu · jolinjo

[Kaynak ve kapsam](https://github.com/jolinjo/qet-mcp) · Git ve Python kurulu olmalı. Projenin tamamını alın. `server.py` komşu modüllere ve verilere ihtiyaç duyar.

```powershell
git clone https://github.com/jolinjo/qet-mcp.git C:\MCP\qet-jolinjo
git -C C:\MCP\qet-jolinjo checkout --detach e4c66c3fbea71dc9b4ea31beeb92ddc3966260bc
python C:\MCP\qet-jolinjo\server.py
```

Son komut standart girişten istek bekler. Ctrl+C ile kapatın ve istemciyi yapılandırın. Yerel sembol araması için `QET_ELEMENTS_DIR` değişkenini `.elmt` dosyalarının bulunduğu koleksiyona yönlendirin. Görüntü oluşturma ve doğrulama işlevleri için geliştiricinin belirttiği uyumlu `qet-cli` gerekir. Önceki sunucunun klasör sınırının bu sunucuda da uygulandığını varsaymayın. Yalnızca deneme dosyalarına erişebilen bir ortam kullanın.

## 3. İstemciyi bağlayın

### Claude Desktop

OpenECraft için en kısa yol, sürüm sayfasındaki işletim sisteminize uygun MCPB paketini açmaktır. Windows x64 paketinin adı `OpenECraft-MCP-0.1.7-windows-x86_64.mcpb`. Kurulumda proje dizini olarak örnek klasörünü seçin. Aynı sunucuyu iki kez eklemeyin.

Elle kurulum veya QET için **Ayarlar → Geliştirici → Yapılandırmayı düzenle** menüsünden `claude_desktop_config.json` dosyasını açın. [JSON örneğindeki](claude-ornek.json) istediğiniz sunucu kaydını mevcut `mcpServers` nesnesine ekleyin. Mevcut ayarları koruyun. Windows yollarında ters eğik çizgileri çift yazın. `python` bulunamazsa `(Get-Command python).Source` çıktısını `command` olarak girin.

jolinjo seçeneği için `qet` kaydının yerine aşağıdaki nesnenin içindeki kaydı kullanın.

```json
{
  "qet-jolinjo": {
    "command": "python",
    "args": ["C:\\MCP\\qet-jolinjo\\server.py"]
  }
}
```

Uygulamadan tamamen çıkıp yeniden açın. Araçlar listesinden sunucuyu kontrol edin. [Yerel sunucu bağlantı kılavuzu](https://modelcontextprotocol.io/docs/develop/connect-local-servers)

### ChatGPT Desktop ve Codex

[OpenAI MCP kılavuzuna](https://developers.openai.com/codex/mcp/) göre ChatGPT masaüstü uygulaması, Codex CLI ve IDE eklentisi aynı yerel Codex ortamında MCP yapılandırmasını paylaşır. Aşağıdaki iki yoldan birini seçin.

**Dosyayla kurulum.** [TOML örneğindeki](codex-ornek.toml) ilgili bölümleri Windows'ta `%USERPROFILE%\.codex\config.toml`, macOS ve Linux'ta `~/.codex/config.toml` dosyasına ekleyin. Dosya yoksa oluşturun. Aynı isimdeki tabloyu tekrarlamayın. Yolları uyarlayın. ChatGPT Desktop'ta yerel Codex ortamını seçin, uygulamayı yeniden açın ve yeni bir oturumda araçları kontrol edin.

**Codex CLI ile kurulum.** Yalnızca kullanacağınız sunucu satırlarını çalıştırın. İki QET seçeneğinden birini tercih edin.

```powershell
codex mcp add openecraft --env OPENECRAFT_MCP_ROOT="C:\MCP\ornekler" -- "C:\MCP\OpenECraft\openecraft-cli.exe" mcp
codex mcp add qet --env QET_MCP_WORKSPACE="C:\MCP\ornekler" -- python "C:\MCP\qet_mcp.py"
codex mcp add qet-jolinjo -- python "C:\MCP\qet-jolinjo\server.py"
codex mcp list
```

Sunucunun listelenmesi yalnızca kayıt işlemini doğrular. Aşağıdaki okuma denemesiyle bağlantıyı sınayın. [Tarayıcıdaki ChatGPT bağlantıları](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) için uzaktan erişilebilen MCP gerekir. Yerel komutları doğrudan bir web adresi olarak girmeyin. Bu örnekler için bilgisayarınızda internetten erişilebilen bir port açmayın.

## 4. İlk okuma denemesi

- **OpenECraft** — “AG_Ana_Dagitim.oec dosyasını aç. Sayfaları listele, kontrolü çalıştır. Kaydetme.” Beklenen sonuç 21 sayfa, 0 hata ve 7 okunabilirlik uyarısı.
- **QET** — “C:\MCP\ornekler\UekMotor.qet dosyasını değiştirmeden sayfa, eleman ve iletken sayılarını getir.” Beklenen sonuç 1, 2 ve 3.
- **jolinjo** — “C:\MCP\ornekler\UekMotor.qet dosyasını aç ve malzeme listesini göster. Dosyaya yazma.” Beklenen sonuç bir motor ve bir üç kutuplu devre kesici.

Eksik araç görürseniz önce seçili sunucunun adını, çalıştırılabilir dosyanın tam yolunu ve proje dizinini kontrol edin. Proje okuma denemesiyle çizim düzenleme, PDF dışa aktarma ve masaüstü uyumluluğu ayrı işlemlerdir.
