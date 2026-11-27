# Network Lab Studio

Windows üzerinde gerçek Cisco IOS laboratuvarları kurun, Ethernet bağlantıları oluşturun ve tarayıcıdaki gerçek cihaz konsolunu kullanın. Ayrı simülasyon modu da vardır.

**1.0.0-rc.1 — ücretsiz, kapalı kaynak arkadaş çevresi betası.** Temiz Windows kurulumu doğrulanmadı. Cisco imajı, QEMU ve Dynamips dahil değildir. Python paketin içindedir.

![Çalışma alanı — simülasyon örneği](screenshots/workspace.png)

[GitHub Release](https://github.com/BOLATAbdusselam/NetworkLabStudio/releases/tag/v1.0.0-rc.1) · [ZIP indir](https://github.com/BOLATAbdusselam/NetworkLabStudio/releases/download/v1.0.0-rc.1/NetworkLabStudio-1.0.0-rc.1-windows-embedded-beta.zip) · [SHA-256](https://github.com/BOLATAbdusselam/NetworkLabStudio/releases/download/v1.0.0-rc.1/NetworkLabStudio-1.0.0-rc.1-windows-embedded-beta.zip.sha256)

Repository private olduğu için sahibinin davet ettiği GitHub hesabıyla giriş yapın.

## Kurulum

1. Repository'nin **Releases** bölümünden `NetworkLabStudio-1.0.0-rc.1-windows-embedded-beta.zip` ve SHA-256 dosyasını indirin. **Source code ZIP uygulama değildir.**
2. ZIP'in tamamını yazılabilir yerel klasöre çıkarın; `runtime` klasörünü ve `.pyc` uygulama dosyalarını bir arada tutun.
3. **Setup.cmd** çalıştırın. Eksik motorlar için kurulum kılavuzunu izleyin; mevcut kurulumları seçmek için Setup sorusunda No seçin.
4. **NetworkLabStudio.cmd** dosyasını açın; tarayıcı otomatik açılır.
5. Yerel emülasyon modunda İmaj Yöneticisi'ne kendi lisanslı Cisco imajınızı ekleyin ve lab oluşturun.

## İlk laboratuvar

İki Cisco 3725 ekleyin, her birine 256 MB RAM verin. Cihazlar kapalıyken FastEthernet0/0 portlarını bağlayın; başlatıp gerçek konsolları açın. Port isimlerini `show ip interface brief` ile doğrulayın. R1'e 10.0.0.1/30, R2'ye 10.0.0.2/30 verip `no shutdown` uygulayın; ping deneyin. Tam komutlar [English README](README.md) içindedir.

Topolojiyi ve IOS konfigürasyonunu ayrı kaydedin; `copy running-config startup-config` kullanın. Tam yedek için cihazları kontrollü durdurun. Kapatmak için **NetworkLabStudio-Stop.cmd** kullanın; aktif cihaz varsa onay gerekir.

## Gereksinimler ve sorun giderme

Windows 11 x64, modern çok çekirdekli CPU, küçük lab için tahmini 8 GB / önerilen 16 GB RAM; ölçülen host 32 GB idi. En az 3 GB boş disk ve imaj/yedek alanı gerekir. Python kurulumu ve PowerShell komutları gerekmez. QEMU/Dynamips ayrı kurulmalıdır; Setup otomatik indirme yapmaz. [Kurulum](INSTALL.html).

Eksik DLL/motor için güvenilir yayıncı kurulumunu seçin; rastgele DLL indirmeyin. Port/kilit hatasında mevcut süreci kapatmayın. Konsol için gerçek IOS boot bekleyin. İmzasız beta paketi için güvenilir SHA-256 değerini kontrol edin; güvenlik özelliklerini kapatmayın.

Cisco 3725/NM-16ESW gerçek test edildi. Cisco 7200 boot doğrulanmadı; IOSv/IOSvL2/IOS XE deneysel. [Cihazlar](SUPPORTED_DEVICES.md), [protokoller](SUPPORTED_PROTOCOLS.md), [sınırlamalar](KNOWN_LIMITATIONS.md). PC kernel/initrd ayrıca sağlanmalıdır.

Kaynak kod özeldir; tüm haklar proje sahibinde saklıdır. Arkadaş çevresine ücretsiz kişisel kullanım izni [TERMS.md](TERMS.md) içindedir. [Üçüncü taraf lisansları](THIRD_PARTY_LICENSES.md) ayrı geçerlidir. Paketleme tersine mühendisliği bütünüyle engellemez.
