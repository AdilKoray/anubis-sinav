# Windows kurulum rehberi

ANUBİS Sınav 1.0.0 R6 • Windows x64 • Sürüm adayı

**Bu kurulum dosyası dijital olarak imzalanmamıştır.** Windows yayıncıyı doğrulayamayabilir. Önce dosyanın kaynağını ve aşağıdaki SHA-256 değerini kontrol edin. Emin değilseniz kurulumu durdurun.

## 1. Doğru dosyayı indirin

[AdilKoray/anubis-sinav sürüm sayfasını açın](https://github.com/AdilKoray/anubis-sinav/releases/tag/v1.0.0-rc.6). Tarayıcıda adresin github.com/AdilKoray/anubis-sinav ile başladığını ve sürüm etiketinin **v1.0.0-rc.6** olduğunu kontrol edin. **Assets** bölümünden şu dosyayı seçin.

`ANUBIS-1.0.0-win-x64-r6.msi`

**85,8 MB** (85.774.336 bayt). ZIP dosyaları kurulum için gerekmez. ANUBİS kendi Python ortamını içerir. Kullanmak için hesap açmanız veya çevrimiçi olmanız gerekmez.

## 2. Dosyayı açmadan önce doğrulayın

Dosya Gezgini’nde MSI dosyasının bulunduğu klasörü açın. Adres çubuğuna **powershell** yazıp Enter tuşuna basın. Açılan pencerede aşağıdaki komutu çalıştırın. Komut dosyayı açıp çalıştırmadan özetini hesaplar.

```powershell
(Get-FileHash -LiteralPath '.\ANUBIS-1.0.0-win-x64-r6.msi' -Algorithm SHA256).Hash
```

**R6 için beklenen SHA-256 değeri**

`E1C6B957AE9558B225D4D58B6C217D4465D352A3972CB8A2975B94227FF35104`

Büyük ve küçük harf farkı önemsizdir. **64 karakterin tümü eşleşmelidir.** Fark varsa dosyayı çalıştırmayın. Resmî sayfadan yeniden indirin. Eşleşme, dosyanın burada belirtilen kopyayla aynı olduğunu gösterir. Yayıncının kimliğini veya dosyanın zararsız olduğunu tek başına kanıtlamaz.

## 3. Yükseltme yapıyorsanız yedek alın

İlk kez kuruyorsanız bu adımı geçin. Mevcut sürümde **Sınavlarım > Yedekle ve geri yükle > Tam yedek al** ile her sınavı ayrı yedekleyin. ANUBİS’i kapatın. **%LOCALAPPDATA%\ANUBIS** klasörünü, özgün JPEG’leri ve dışarıda tuttuğunuz dosyaları yetkili bir konuma kopyalayın. Aynı Windows hesabında devam edin.

---

# Windows uyarıları ve kurulum

## 4. Uyarının türünü ayırt edin

Doğruladığınız MSI dosyasını çift tıklayın. Uyarıların metni Windows sürümüne ve kurum ayarlarına göre değişebilir.

### “Windows bilgisayarınızı korudu” veya “Bilinmeyen yayıncı”

SmartScreen dosyayı henüz tanımıyor olabilir. İmzasız pakette yayıncı doğrulanamaz. **Ek bilgi** bölümünde dosya adını kontrol edin. Yalnızca kaynak ve özet eşleşiyorsa, başka bir tehdit uyarısı yoksa ve kurumunuz izin veriyorsa **Yine de çalıştır** seçeneğiyle devam edebilirsiniz. Şüpheniz varsa iptal edin.

### “Kuruluşunuz engelledi” veya Akıllı Uygulama Denetimi

Devam seçeneği yoksa durun. Güvenlik ayarlarını değiştirmeyin. Kurumunuzun bilgi işlem birimine sürüm bağlantısını ve SHA-256 değerini iletin. Beklenmedik bir yönetici parolası istenirse işlemi iptal edin.

### Virüs, tehdit veya karantina bildirimi

**Kurulumu durdurun.** Windows Güvenliği > Virüs ve tehdit koruması > Koruma geçmişi bölümünü kontrol edin. Dosyayı karantinadan çıkarmayın. Defender’ı kapatmayın veya dosyaya istisna eklemeyin.

## 5. Kurulumu tamamlayın

**Visual C++ eksikse** [Microsoft’un resmî x64 paketini indirin](https://aka.ms/vc14/vc_redist.x64.exe). Gereken sürüm v14 x64 14.44.35211 veya üzeridir. Gerekirse bilgi işlemden yardım alın. Önkoşul karşılandıktan sonra ANUBİS kurulumunu yeniden açın.

**Lisansı okuyun.** Yedi bölümü sırayla inceleyin. **Onay ekranına geç** düğmesine basın. Kabul ediyorsanız **Okudum, onaylıyorum** kutusunu işaretleyip **Devam et** düğmesine basın. Geri dönerseniz onay sıfırlanır. Kabul etmiyorsanız **İptal** ile çıkın.

**Kurulum klasörünü** kontrol edin. **Yükle** ve ardından **Kapat** düğmelerini kullanın. Masaüstünden **ANUBİS Sınav** kısayolunu açın.

## 6. İlk kontrolü yapın

İlk kullanımda **Yardım Merkezi > Adım adım** bölümündeki kurgusal sınavla başlayın. Yükseltmede **Sınavlarım** ekranında kayıtlarınızı kontrol edin. Eksik kayıt görürseniz dosyaların üzerine yazmayın. Öğrenci bilgilerini, taramaları ve yedekleri GitHub’a yüklemeyin.

[SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) • [Akıllı Uygulama Denetimi](https://support.microsoft.com/tr-tr/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions) • [Koruma geçmişi](https://support.microsoft.com/tr-tr/windows/security/windows-security/protection-history-in-the-windows-security-app) • [Get-FileHash](https://learn.microsoft.com/tr-tr/powershell/module/microsoft.powershell.utility/get-filehash)
