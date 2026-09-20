# Video’dan Sahne Analizi + AI Müzik (MusicGen)

Videodaki sahneyi BLIP ile tanımlayıp Meta **MusicGen** ile müzik üretir; üretilen müziği videoya monte eder. Google Colab (GPU) için hazırlanmıştır.

## Ne yapıyor?

1. Video yükler
2. Ortadaki kareyi **BLIP** ile açıklar (sahne tanımı)
3. **MusicGen** ile sinematik arka plan müziği üretir
4. Müziği videoya ekleyip `SONUC.mp4` indirir

## Teknolojiler

- Python
- PyTorch + CUDA
- Meta AudioCraft / MusicGen
- Hugging Face Transformers (BLIP)
- MoviePy + FFmpeg
- Google Colab

## Nasıl çalıştırılır?

1. [Google Colab](https://colab.research.google.com/) açın
2. Runtime → **T4 GPU** seçin
3. `video_ai_musicgen.ipynb` dosyasını yükleyin
4. Kurulum hücrelerini çalıştırın → **Runtime → Restart session**
5. Ana hücreyi çalıştırıp video yükleyin

Montaj süresi uyuşmazlığında notebook’taki “akıllı montaj” hücresini kullanın.

## Proje dosyaları

- `video_ai_musicgen.ipynb` — kurulum, üretim, montaj
- `requirements.txt` — bağımlılıklar (Colab’da çoğu hücre içinden kurulur)

## Not

Model ağırlıkları ilk çalıştırmada indirilir. Yerel çalıştırma için güçlü bir NVIDIA GPU önerilir; Colab T4 ile test edilmiştir.
