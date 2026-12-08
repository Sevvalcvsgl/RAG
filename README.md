# Akademik Makale Arama ve RAG İçin Bilgi Getirme Sistemi

Bu proje, arXiv platformundan elde edilen akademik makaleler üzerinde metin vektörleştirme, anlamsal benzerlik hesaplama ve en yakın komşu arama algoritmalarını incelemek amacıyla geliştirilmiştir.

Çalışmada, akademik makale özetleri sayısal vektörlere dönüştürülmüş; Exact k-NN ve HNSW algoritmaları karşılaştırılarak arama hızı ve doğruluk arasındaki ilişki değerlendirilmiştir. Ayrıca kosinüs benzerliği kullanılarak gerçek bir kullanıcı sorgusuna en uygun akademik makaleler belirlenmiştir.

## 1. Projenin Amacı

Projenin temel amacı, büyük metin koleksiyonlarında anlamsal olarak benzer içeriklerin nasıl bulunabileceğini incelemek ve farklı vektör arama yaklaşımlarının performanslarını karşılaştırmaktır.

Bu kapsamda RAG (Retrieval-Augmented Generation) sistemlerinin bilgi getirme aşamasına yönelik bir deney gerçekleştirilmiştir.

## 2. Veri Seti

Veriler, arXiv akademik makale platformunun API'si üzerinden elde edilmiştir.

Çalışmada aşağıdaki kategorilerden yararlanılmıştır:

- `cs.AI`: Yapay zekâ
- `cs.CL`: Hesaplamalı dilbilim
- `cs.IR`: Bilgi erişimi
- `cs.LG`: Makine öğrenmesi

Veri setinde her makale için aşağıdaki bilgiler tutulmuştur:

- Makale ID'si
- Makale başlığı
- Makale özeti
- Makalenin kaynak bağlantısı

**Hedef veri büyüklüğü:** 5.000 akademik makale.

## 3. Kullanılan Yöntemler

### 3.1. Metinlerin Vektörleştirilmesi (Embedding)

Akademik makale özetleri, `sentence-transformers/all-MiniLM-L6-v2` modeli kullanılarak 384 boyutlu sayısal vektörlere dönüştürülmüştür.

Bu işlem sayesinde metinler arasındaki anlamsal benzerliklerin matematiksel olarak karşılaştırılması mümkün hâle getirilmiştir.

### 3.2. Kosinüs Benzerliği (Cosine Similarity)

Kosinüs benzerliği, sorgu vektörü ile makale vektörleri arasındaki yön benzerliğini ölçmek için kullanılmıştır.

Bu yöntem aracılığıyla birbirine anlamsal olarak yakın makaleler belirlenmiş ve en yüksek benzerlik değerine sahip sonuçlar sıralanmıştır.

### 3.3. Exact k-NN ve HNSW Karşılaştırması

Çalışmada iki farklı en yakın komşu arama yaklaşımı incelenmiştir:

- **Exact k-NN:** Tüm vektörleri tarayarak kesin en yakın komşuları bulur.
- **HNSW (Hierarchical Navigable Small World):** Grafik tabanlı yaklaşık en yakın komşu arama yöntemidir.

İki yöntem, aynı vektör veri kümesi üzerinde arama süresi ve komşu sonuçlarının örtüşmesi bakımından karşılaştırılmıştır.

### 3.4. HNSW Parametre Analizi

HNSW algoritmasının `ef` parametresinin arama performansına etkisi incelenmiştir.

Aşağıdaki değerler kullanılmıştır:

`ef = [10, 20, 50, 100, 200]`

Farklı parametre değerlerinde Recall@10 ve sorgu süreleri değerlendirilmiştir.

## 4. Değerlendirme Metrikleri

- **Recall@10:** HNSW tarafından bulunan ilk 10 komşunun Exact k-NN sonuçlarıyla ne ölçüde örtüştüğünü ölçer.
- **Sorgu Süresi:** Arama işleminin tamamlanması için geçen süreyi ölçer.
- **Hızlanma Oranı:** Exact k-NN ve HNSW sorgu sürelerinin karşılaştırılmasını sağlar.
- **Cosine Similarity:** Kullanıcı sorgusu ile akademik makale özetleri arasındaki anlamsal benzerliği değerlendirir.

## 5. RAG İçin Gerçek Sorgu Deneyi

Çalışmanın son bölümünde örnek bir kullanıcı sorgusu kullanılmıştır:

"How can retrieval augmented generation use external documents to improve the accuracy of question answering systems?"

Sorgu, makale özetlerinde kullanılan aynı embedding modeliyle vektöre dönüştürülmüştür.

Ardından bütün makale vektörleriyle kosinüs benzerliği hesaplanmış ve en yüksek benzerlik değerine sahip beş akademik makale listelenmiştir.

Bu deney, RAG sistemlerinin bilgi getirme (retrieval) ve bağlam seçimi (context selection) aşamalarını göstermektedir. Bu çalışmada dil modeliyle cevap üretimi gerçekleştirilmemiştir.

## 6. Kullanılan Teknolojiler ve Kütüphaneler

- Python
- Pandas
- NumPy
- Requests
- Feedparser
- Sentence Transformers
- Scikit-learn
- HNSWlib
- Matplotlib

## 7. Proje Dosyaları

| Dosya | Açıklama |
|---|---|
| `YapayZeka1.ipynb` | Veri toplama, vektörleştirme, benzerlik hesaplama ve algoritma karşılaştırmaları |
| `arxiv_5000.csv` | arXiv üzerinden elde edilen akademik makale verileri |
| `arxiv_embeddings.npy` | Makale özetlerinden oluşturulan vektör matrisi |

## 8. Çalıştırma

Notebook, Google Colab ortamında çalıştırılabilecek şekilde hazırlanmıştır.

1. Notebook dosyasını Google Colab ortamında açın.
2. Hücreleri sırasıyla çalıştırın.
3. İlk aşamada arXiv API üzerinden makaleler toplanarak `arxiv_5000.csv` dosyası oluşturulur.
4. Sonraki aşamalarda metinler vektörleştirilir ve arama deneyleri gerçekleştirilir.

Gerekli kütüphaneler notebook içerisinde kurulum komutlarıyla belirtilmiştir.

## 9. Projenin Kapsamı

Bu çalışma kapsamında metinlerin vektör temsilleri, anlamsal benzerlik hesaplama, kesin ve yaklaşık en yakın komşu arama algoritmaları ve RAG sistemlerinin bilgi getirme aşaması incelenmiştir. Çalışmanın temel odağı, vektör tabanlı arama yöntemlerinin performansını değerlendirmek ve akademik kaynakların anlamsal sorgular aracılığıyla bulunabilirliğini incelemektir.
