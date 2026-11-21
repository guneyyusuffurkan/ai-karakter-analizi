# 📝 NLP Tabanlı Mülakat ve Karakter Analiz Sistemi

Adayların açık uçlu mülakat sorularına verdikleri yanıtları hem **kural tabanlı lokal kelime frekansı algoritması** hem de **Google Gemini LLM** ile hibrit olarak değerlendiren, sonuçları radar grafiği üzerinde karşılaştıran ve indirilebilir PDF raporu üreten Streamlit tabanlı web uygulaması.

## 🚀 Öne Çıkan Özellikler

* **Hibrit Analiz Mimarisi:** Aday yanıtlarını iki bağımsız değerlendirme katmanından geçirir:
  * **Lokal NLP Metrik Motoru (`LokalNLPAnaliz`):** 5 temel yetkinlik sözlüğü üzerinden kelime frekansı ve ağırlıklandırma algoritması ile objektif taban puanı (5.0 – 10.0 aralığında) hesaplar.
  * **LLM Semantik Motoru (Gemini 2.5 Flash):** Yanıtların bağlamını, tutarlılığını ve derinliğini kıdemli İK uzmanı perspektifiyle yorumlayarak yapılandırılmış JSON çıktısı üretir.
* **5 Temel Yetkinlik Kriteri:** Adaylar *Liderlik*, *Takım Çalışması*, *Problem Çözme*, *İletişim* ve *Risk Alma* eksenlerinde 10 üzerinden değerlendirilir.
* **İnteraktif Radar Grafiği:** Plotly (`go.Scatterpolar`) kullanılarak lokal algoritma skorları ile LLM semantik skorları aynı radar grafik üzerinde görsel olarak kıyaslanır.
* **Otomatik PDF Raporlama:** Adayın bilgilerini, iki motorun puanlarını, detaylı yetkinlik yorumlarını ve gelişime açık yönlerini içeren raporu Türkçe karakter uyumlu (`FPDF`) şekilde tek tıkla PDF olarak indirilebilir hale getirir.
* **İlişkisel Veritabanı Kaydı:** Aday kimlik bilgileri ve 7 mülakat sorusuna verilen yanıtlar yerel `SQLite` (`KarakterAnalizi.db`) veritabanında ilişkisel tablolar (`aday_bilgi`, `aday_cevaplar`) halinde saklanır.

## 🛠️ Kullanılan Teknolojiler

* **Arayüz:** Streamlit
* **Yapay Zeka & NLP:** Google Generative AI (`gemini-2.5-flash`), Özel Python Kelime Frekansı Motoru
* **Veri Görselleştirme:** Plotly (`graph_objects`)
* **Veritabanı:** SQLite3
* **Raporlama:** FPDF

## 📂 Proje Yapısı

```text
ai-karakter-analizi/
├── app.py               # Ana Streamlit uygulaması, NLP motoru, LLM entegrasyonu ve PDF üretici
├── KarakterAnalizi.db   # Aday bilgileri ve cevaplarının tutulduğu SQLite veritabanı
└── README.md            # Proje dokümantasyonu
```

## 🗄️ Veritabanı Şeması (`KarakterAnalizi.db`)

Uygulama başlatıldığında `veritabani_olustur()` fonksiyonu otomatik olarak iki ilişkisel tablo oluşturur:

* **`aday_bilgi`:** `id` (PK), `isim` (TEXT), `pozisyon` (TEXT)
* **`aday_cevaplar`:** `id` (PK), `aday_id` (FK -> `aday_bilgi.id`), `c1` ... `c7` (TEXT)

## ⚙️ Kurulum ve Çalıştırma

1. **Depoyu klonlayın:**
   ```bash
   git clone [https://github.com/guneyyusuffurkan/ai-karakter-analizi.git](https://github.com/guneyyusuffurkan/ai-karakter-analizi.git)
   cd ai-karakter-analizi
   ```

2. **Gerekli kütüphaneleri yükleyin:**
   ```bash
   pip install streamlit google-generativeai plotly fpdf2
   ```

3. **API Anahtarını Yapılandırın:**
   `app.py` içerisindeki `GOOGLE_API_KEY` değişkenine kendi Google AI Studio (Gemini) API anahtarınızı tanımlayın. *(Güvenlik için anahtarı ortam değişkeni veya `.streamlit/secrets.toml` üzerinden okumanız önerilir.)*

4. **Uygulamayı başlatın:**
   ```bash
   streamlit run app.py
   ```

## 📊 Çalışma Mantığı ve Puanlama Akışı

1. **Veri Girişi & Kayıt:** Aday; adını, başvurduğu pozisyonu ve 7 açık uçlu mülakat sorusunun yanıtlarını arayüz üzerinden girer. Veriler `KarakterAnalizi.db` veritabanına kaydedilir.
2. **Lokal NLP Skorlaması:** `LokalNLPAnaliz` sınıfı tüm yanıtları küçük harfe dönüştürür, her kategoriye ait 10 anahtar kelimenin geçiş sıklığını sayar ve `5.0 + (eşleşme_sayısı * 1.5)` formülüyle (maksimum `10.0`) lokal skoru hesaplar.
3. **LLM Semantik Analizi:** Tüm yanıtlar yapılandırılmış bir sistem promptu ile `gemini-2.5-flash` modeline gönderilir. Model; her yetkinlik için 10 üzerinden puan, gerekçeli değerlendirme ve genel gelişim alanlarını içeren bir JSON nesnesi döndürür.
4. **Görselleştirme ve Raporlama:** İki motorun ürettiği skorlar arayüzde yan yana kartlar halinde listelenir, Plotly radar grafiğine dökülür ve `pdf_olustur()` fonksiyonu ile PDF dosyası olarak dışa aktarılır.
