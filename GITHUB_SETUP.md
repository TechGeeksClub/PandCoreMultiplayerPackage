# GitHub'a Yayınlama Talimatları

Bu Unity projesini GitHub'da yayınlayıp diğer projelerde kullanmak için aşağıdaki adımları takip edin.

## 1. GitHub'da Repository Oluşturun

1. GitHub'a giriş yapın: https://github.com
2. Sağ üstten **New repository** butonuna tıklayın
3. Repository adını girin: `PandCoreMultiplayerPackage`
4. Description: "Unity Multiplayer Package"
5. Public veya Private seçin (package kullanımı için Public önerilir)
6. **Do NOT** initialize with README (çünkü zaten var)
7. **Create repository** butonuna tıklayın

## 2. Git ile Repository'yi Bağlayın

Terminal/PowerShell'de projenizin ana klasöründe şu komutları çalıştırın:

```bash
# Git'i initialize edin (eğer henüz yapılmadıysa)
git init

# Git kullanıcı bilgilerinizi ayarlayın (eğer henüz yapılmadıysa)
git config user.name "HamzaElif"
git config user.email "your.email@example.com"

# Tüm dosyaları staging'e ekleyin
git add .

# İlk commit yapın
git commit -m "Initial commit: Unity Multiplayer Package"

# GitHub repository'sini remote olarak ekleyin
git remote add origin https://github.com/HamzaElif/PandCoreMultiplayerPackage.git

# Ana branch'i main olarak ayarlayın
git branch -M main

# Değişiklikleri GitHub'a gönderin
git push -u origin main
```

## 3. Package.json'daki Repository URL'sini Güncelleyin

`package.json` dosyasındaki repository URL'yi kendi GitHub URL'nizle güncelleyin:

```json
"repository": {
  "type": "git",
  "url": "https://github.com/YOUR_GITHUB_USERNAME/PandCoreMultiplayerPackage.git"
}
```

## 4. Release/Versiyon Oluşturun

Package'ı kullanmak için GitHub'da release oluşturun:

1. GitHub repository sayfasında **Releases** sekmesine gidin
2. **Create a new release** butonuna tıklayın
3. Tag: `v1.0.0` (package.json'daki versiyonla eşleşmeli)
4. Title: `Version 1.0.0`
5. Description yazın
6. **Publish release** butonuna tıklayın

## 5. Diğer Unity Projelerinde Kullanım

### Yöntem 1: Git URL ile (Önerilen)

1. Unity'de diğer bir projeyi açın
2. **Window → Package Manager** açın
3. **+** butonuna tıklayın
4. **Add package from git URL** seçin
5. Şu URL'yi girin:
   ```
   https://github.com/HamzaElif/PandCoreMultiplayerPackage.git?path=/#v1.0.0
   ```

### Yöntem 2: Manifest.json ile

`Packages/manifest.json` dosyasına şu satırı ekleyin:

```json
{
  "dependencies": {
    "com.hamzaelif.pandcore-multiplayer": "https://github.com/HamzaElif/PandCoreMultiplayerPackage.git#v1.0.0"
  }
}
```

### Yöntem 3: Yerel Path ile

1. Package klasörünü bilgisayarınızda bir yere kopyalayın
2. Unity'de **Window → Package Manager** açın
3. **+** butonuna tıklayın
4. **Add package from disk** seçin
5. `package.json` dosyasını seçin

## 6. Versiyon Güncellemesi (Gelecekte)

Package'ı güncellediğinizde:

1. `package.json` dosyasındaki versiyonu değiştirin (örn: `1.0.1`)
2. Değişiklikleri commit edin ve push edin:
   ```bash
   git add .
   git commit -m "Update to version 1.0.1"
   git push
   ```
3. `CHANGELOG.md` dosyasını güncelleyin
4. GitHub'da yeni bir release oluşturun (`v1.0.1`)
5. Kullanıcılar Package Manager'da versiyonu güncelleyebilir

## Önemli Notlar

- Repository'nin **Public** olması gerekir (ya da kullanmak isteyen kişiye erişim vermelisiniz)
- Her versiyon değişikliğinde release oluşturmalısınız
- `package.json` dosyası her zaman güncel olmalı
- README.md dosyası package açıklaması ve kullanım talimatlarını içermelidir

## Troubleshooting

### Package Manager'da görünmüyor

- URL'yi kontrol edin
- Repository'nin public olduğundan emin olun
- Git URL sonunda `/#v1.0.0` gibi versiyon tag'i olduğundan emin olun

### Dependency hataları

- `package.json`'daki dependencies'i kontrol edin
- Unity versiyonunun uyumlu olduğundan emin olun (6000.0)

### İzin hatası

- GitHub repository'nin public olduğundan emin olun
- Ya da kullanıcılara repository erişim hakkı verin

