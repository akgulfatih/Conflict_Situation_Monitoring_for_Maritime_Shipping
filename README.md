# Conflict Situation Monitoring for Maritime Shipping

Bu proje, küresel deniz taşımacılığı ve enerji piyasaları açısından kritik öneme sahip **Basra Körfezi (Hürmüz Boğazı)** ve **Kızıldeniz (Babülmendep Boğazı)** bölgelerindeki uydu termal anomalilerini (NASA FIRMS) uluslararası çatışma haberleriyle (Al Jazeera & BBC) ilişkilendirerek erken uyarı sistemi oluşturmayı amaçlamaktadır.

## Proje Yapısı
* `conflict_monitoring.ipynb`: Veri toplama, temizleme, DBSCAN kümeleme, istatistiksel testler, makine öğrenmesi modelleri ve görselleştirmeleri içeren ana Jupyter Notebook dosyası.
* `dashboard.png`: 4 panelli yönetici özeti görseli (300 DPI).
* `requirements.txt`: Gerekli Python kütüphaneleri.

## Kurulum ve Veritabanı (PostgreSQL & Docker)

1. **Gerekli Kütüphaneleri Kurun:**
   ```bash
   pip install -r requirements.txt
   ```

2. **PostgreSQL Veritabanını Docker ile Başlatın:**
   ```bash
   docker run --name proj-postgres \
     -e POSTGRES_USER=proj \
     -e POSTGRES_HOST_AUTH_METHOD=trust \
     -e POSTGRES_DB=conflict_monitoring \
     -p 5432:5432 \
     -d postgres:16
   ```

3. **Analizi Çalıştırın:**
   * [NASA FIRMS](https://nasa.gov) üzerinden ücretsiz bir `MAP_KEY` edinin ve notebook içindeki ilgili değişkene ekleyin.
   * Jupyter Notebook'u açın ve **Kernel → Restart & Run All** seçeneği ile tüm veri boru hattını (`firms_detections`, `news_articles`, `thermal_events`, `event_matches`) baştan sona çalıştırın.

## Veri Kaynakları
* **Uydu Termal Verisi:** NASA FIRMS (`VIIRS_SNPP_SP`), 1 Haziran 2025 – 30 Kasım 2025.
* **Haber Verisi:** Al Jazeera ve BBC (Google News RSS üzerinden), 1 Haziran 2025 – 30 Kasım 2025.
