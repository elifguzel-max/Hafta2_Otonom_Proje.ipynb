# Otonom Araç Telemetri Verisi Üretimi ve Ön İşleme

Bu proje, **Uludağ Üniversitesi Yapay Zeka Topluluğu (TALOS)** eğitim programı kapsamında geliştirilmiştir. Otonom bir aracın 60 saniyelik şehir içi test sürüşüne ait sentetik hız ve LiDAR/Radar engel mesafesi verilerinin modellenmesi, gerçekçi sensör arızalarının simüle edilmesi, veri temizliği ve telemetri analizi süreçlerini kapsamaktadır.

## Proje Özeti ve Senaryo

Otonom sürüş algoritmalarının test edilebilmesi için gerçek yol koşullarını yansıtan telemetri verilerine ihtiyaç duyulur. Bu çalışmada 60 saniyelik bir sürüş senaryosu kurgulanmıştır:
* **0 - 20. saniye:** Aracın $20\text{ km/saat}$ hızdan $75\text{ km/saat}$ hıza çıkışı ve öndeki engele yaklaşması.
* **20 - 35. saniye:** Ortalama $75\text{ km/saat}$ hızla seyir ve engel mesafesinin kritik seviyelere düşmesi.
* **35 - 45. saniye:** Engel algılandığı için aracın hızını $15\text{ km/saat}$ seviyesine düşürerek güvenli frenleme yapması.
* **45 - 60. saniye:** Tehlikenin geçmesiyle aracın tekrar $50\text{ km/saat}$ hıza ulaşması.

Ayrıca gerçek dünya sensör hatalarını simüle etmek amacıyla 12. ve 41. saniyelere kayıp hız verisi (`NaN`), 25. saniyeye ise fiziksel olarak imkansız hatalı mesafe ölçümü (`-14.5 m`) eklenerek veri ön işleme adımları uygulanmıştır.

## Kullanılan Kütüphaneler

* **NumPy:** Zaman serisi oluşturma (`arange`), doğrusal geçişler (`linspace`), normal dağılımlı sensör gürültüsü ekleme (`random.normal`) ve kasıtlı sensör arızaları (`np.nan`) üretme.
* **Pandas:** Üretilen ham sensör dizilerini yapılandırılmış bir `DataFrame` tablosuna aktarma, hatalı/kayıp ölçümleri temizleme ve kritik fren anlarını analiz etme.
* **Matplotlib:** Zaman-hız değişimi ve engel mesafesi profillerini görselleştirme.

## Kurulum ve Çalıştırma

Projeyi kendi bilgisayarınızda veya Google Colab üzerinde çalıştırmak için aşağıdaki adımları izleyebilirsiniz:

1. Depoyu bilgisayarınıza klonlayın:
   ```bash
   git clone https://github.com/kullanici-adiniz/autonomous-telemetry-analysis.git
   cd autonomous-telemetry-analysis
   ```

2. Gerekli kütüphaneleri yükleyin:
   ```bash
   pip install numpy pandas matplotlib jupyter
   ```

3. Jupyter Notebook dosyasını açarak hücreleri sırayla çalıştırın:
   ```bash
   jupyter notebook autonomous_telemetry_analysis.ipynb
   ```

## Depo Yapısı

* `autonomous_telemetry_analysis.ipynb`: Sentetik veri üretimi ve telemetri işleme kodlarını içeren ana proje defteri.
* `01_NumPy_Notlari.md`: NumPy temelleri ve otonom araçlarda kullanım senaryoları.
* `02_Pandas_Notlari.md`: Pandas ile veri ön işleme ve otonom araç kara kutu analizi notları.
* `03_Matplotlib_Notlari.md`: Matplotlib görselleştirme teknikleri ve sürüş telemetrisi grafik analizleri.