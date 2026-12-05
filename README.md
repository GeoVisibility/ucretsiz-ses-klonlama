# Ücretsiz Ses Klonlama: Google Colab ile Kendi Türkçe Sesinizi Yapay Zekâya Öğretin

![Ücretsiz Ses Klonlama – Google Colab ile kendi Türkçe sesinizi yapay zekâya öğretin](assets/kapak.jpg)

Açık kaynaklı **VoxCPM2** modelini, kendi okuma kayıtlarınızla ücretsiz **Google Colab** T4 GPU'sunda LoRA yöntemiyle eğitip istediğiniz metni kendi sesinizle seslendirmenizi sağlayan iki Colab defteri ve hazır okuma metinleri.

📖 **Adım adım rehber:** [Ücretsiz Ses Klonlama: Google Colab ile Kendi Türkçe Sesinizi Yapay Zekâya Öğretin – DeepMineAI](https://www.deepmineai.com/ucretsiz-ses-klonlama-google-colab/)

## Dosyalar

| Dosya | Ne işe yarar? | Colab'da aç |
|---|---|---|
| [`ses-klonlama-okuma-metinleri.txt`](ses-klonlama-okuma-metinleri.txt) | Kaydedeceğiniz 6 bölüm, 165 cümle | – |
| [`ses-klonlama-egitim-colab.ipynb`](ses-klonlama-egitim-colab.ipynb) | Kayıtları Whisper ile cümle cümle hizalar, VoxCPM2'ye LoRA eğitimi yapar (~1 saat) | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GeoVisibility/ucretsiz-ses-klonlama/blob/main/ses-klonlama-egitim-colab.ipynb) |
| [`ses-klonlama-seslendirme-colab.ipynb`](ses-klonlama-seslendirme-colab.ipynb) | Eğitilmiş modelle istediğiniz metni sizin sesinizle okutur | [![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GeoVisibility/ucretsiz-ses-klonlama/blob/main/ses-klonlama-seslendirme-colab.ipynb) |

## Hızlı başlangıç

1. **Kayıt:** Okuma metinlerinin her bölümünü ayrı bir WAV dosyasına kaydedin: `bolum1.wav` … `bolum6.wav`.
2. **Drive:** Altı dosyayı Google Drive'da bir klasöre yükleyin (örnek: `Drive'ım > ses-kayitlarim`).
3. **Eğitim:** Eğitim defterini Colab'da açın, *Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU* seçin. AYARLAR hücresindeki `DRIVE_KLASOR` satırını klasörünüze göre düzenleyin (örnek: `/content/drive/MyDrive/ses-kayitlarim`), ardından *Tümünü çalıştır* deyin.
4. **Seslendirme:** Eğitim bitince seslendirme defterini açın, `METIN` alanına metninizi yazın ve *Tümünü çalıştır* deyin.

Çıktılar Drive'da kalır:
- `ses_klonu_cikti/`: `ses_lora/`, `ses_lora.zip`, `referans_temiz.wav`, `test_*.wav`, `hizalama_raporu.csv`
- `ses_klonu_seslendirmeler/`: Üretilen sesler

> Colab, Drive'ı `/content/drive/MyDrive` altında görür. Tarayıcının adres çubuğundaki `drive.google.com/...` adresi `DRIVE_KLASOR` için çalışmaz.

## Gereksinimler

- Google hesabı (Drive + Colab, ücretsiz katman yeterli)
- Sessiz bir ortamda alınmış temiz bir okuma kaydı (yaklaşık 10 dakika konuşma)
- Eğitim boyunca açık kalan bir tarayıcı sekmesi

## Sık karşılaşılan sorunlar

- **Klasör bulunamadı:** Defter, Drive'ınızda `.wav` içeren klasörleri listeler. `DRIVE_KLASOR` satırını bunlardan biriyle değiştirin.
- **"6 .wav kaydı bekleniyordu":** Kayıt klasöründe yalnızca 6 bölüm dosyası olmalı.
- **Kurulumdan sonra "numpy … dtype size changed":** *Çalışma zamanı → Oturumu yeniden başlat* deyip defteri tekrar çalıştırın.
- **Çok az cümle eşleşti:** `hizalama_raporu.csv` dosyasına bakın. Atlanan cümle çoksa kaydı daha sessiz bir ortamda yenileyin.

## Önemli: izin ve sorumlu kullanım

Yalnızca **kendi sesinizi** veya sesini kullanmanız için **açık izin** aldığınız bir kişinin sesini kullanın. Üretilen sesi gerçek bir kayıtmış gibi sunmayın. Eğitilmiş LoRA dosyalarını herkese açık paylaşmayın; bu dosyalar sizin sesinizi üretebilir.

## Kullanılan açık kaynak projeler

- [VoxCPM / VoxCPM2](https://github.com/OpenBMB/VoxCPM) – OpenBMB (Apache-2.0)
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) – konuşma tanıma ve hizalama

---

Hazırlayan: [DeepMineAI](https://www.deepmineai.com/) · Rehberin tamamı: [deepmineai.com/ucretsiz-ses-klonlama-google-colab](https://www.deepmineai.com/ucretsiz-ses-klonlama-google-colab/)
