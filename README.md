# Bank Transaction Analysis: Clustering & Classification

Proyek machine learning untuk analisis transaksi bank menggunakan teknik clustering dan klasifikasi untuk deteksi pola transaksi dan identifikasi anomali keuangan.

## 📋 Deskripsi Proyek

Proyek ini mengimplementasikan dua tahap analisis machine learning:
1. **Clustering (Unsupervised Learning)**: Mengelompokkan transaksi berdasarkan pola perilaku
2. **Classification (Supervised Learning)**: Memprediksi kategori transaksi berdasarkan hasil clustering

Dataset berisi 2.512 sampel data transaksi bank yang mencakup berbagai atribut seperti jumlah transaksi, lokasi, demografi nasabah, dan pola penggunaan - ideal untuk eksplorasi deteksi penipuan (fraud detection) dan identifikasi anomali.

## 📊 Dataset

### Informasi Dataset
Dataset menyajikan gambaran mendalam mengenai perilaku transaksi dan pola aktivitas keuangan dengan fitur-fitur berikut:

#### Fitur Utama
- **TransactionID**: Pengidentifikasi unik untuk setiap transaksi
- **AccountID**: ID unik untuk setiap akun
- **TransactionAmount**: Nilai transaksi dalam mata uang
- **TransactionDate**: Tanggal dan waktu transaksi
- **TransactionType**: Tipe transaksi (`Credit` atau `Debit`)
- **Location**: Lokasi geografis transaksi (kota di Amerika Serikat)
- **DeviceID**: ID perangkat yang digunakan
- **IP Address**: Alamat IPv4 saat transaksi
- **MerchantID**: ID unik merchant
- **AccountBalance**: Saldo akun setelah transaksi
- **PreviousTransactionDate**: Tanggal transaksi terakhir
- **Channel**: Kanal transaksi (`Online`, `ATM`, atau `Branch`)
- **CustomerAge**: Usia pemilik akun
- **CustomerOccupation**: Profesi pengguna (`Doctor`, `Engineer`, `Student`, `Retired`)
- **TransactionDuration**: Lama waktu transaksi (dalam detik)
- **LoginAttempts**: Jumlah upaya login sebelum transaksi

### File Dataset
- `bank_transactions_data_edited.xlsx` / `.csv`: Dataset asli
- `data_clustering.csv`: Hasil clustering dengan label encoded
- `data_clustering_inverse.csv`: Hasil clustering dengan label asli (inverse transform)

## 🔧 Instalasi

### Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn yellowbrick joblib
```

### Library yang Digunakan
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn
- **Clustering Visualization**: yellowbrick
- **Model Persistence**: joblib

## 🚀 Cara Menggunakan

### 1. Clustering Analysis
Buka dan jalankan notebook `Clustering.ipynb`:
```python
# Notebook ini mencakup:
# - Loading dan eksplorasi data
# - Data cleaning dan preprocessing
# - Feature engineering (binning usia)
# - Label encoding untuk fitur kategorikal
# - Standardisasi fitur numerik
# - Dimensionality reduction dengan PCA
# - K-Means clustering
# - Evaluasi dengan Silhouette Score
# - Visualisasi hasil clustering
```

**Output**: 
- `data_clustering.csv`: Dataset dengan cluster labels
- `model_clustering.h5`: Model KMeans yang tersimpan
- `PCA_model_clustering.h5`: Model PCA yang tersimpan

### 2. Classification Analysis
Buka dan jalankan notebook `Klasifikasi.ipynb`:
```python
# Notebook ini mencakup:
# - Loading data hasil clustering
# - One-hot encoding untuk fitur kategorikal
# - Split data training dan testing
# - Training model (Decision Tree & Random Forest)
# - Hyperparameter tuning
# - Evaluasi model dengan metrics
# - Model comparison
```

**Output**:
- `decision_tree_model.h5`: Model Decision Tree
- `explore_RandomForest_classification.h5`: Model Random Forest exploration
- `tuning_classification.h5`: Model hasil tuning

## 📈 Metodologi

### Tahap 1: Clustering
1. **Data Preprocessing**
   - Handling missing values
   - Feature selection (drop kolom non-numerik/ID)
   - Binning untuk CustomerAge (Young, Adult, Senior)
   - Label encoding untuk fitur kategorikal

2. **Feature Engineering**
   - Standardisasi dengan StandardScaler
   - Dimensionality reduction dengan PCA

3. **Clustering**
   - Algoritma: K-Means
   - Evaluasi optimal clusters dengan Elbow Method & Silhouette Score
   - Visualisasi clusters dengan scatter plots

4. **Interpretasi**
   - Analisis karakteristik setiap cluster
   - Inverse transform untuk interpretasi hasil

### Tahap 2: Classification
1. **Data Preparation**
   - Load data hasil clustering
   - One-hot encoding untuk fitur kategorikal
   - Train-test split (proporsi sesuai implementasi)

2. **Model Training**
   - Decision Tree Classifier (baseline)
   - Random Forest Classifier
   - Hyperparameter tuning dengan GridSearch/RandomizedSearch

3. **Evaluation**
   - Metrics: Accuracy, Precision, Recall, F1-Score
   - Classification report untuk analisis detail
   - Model comparison


## 📊 Hasil dan Evaluasi

### Clustering Metrics
- **Silhouette Score**: Evaluasi kualitas clustering
- **Elbow Method**: Penentuan jumlah optimal clusters
- **Visual Analysis**: Scatter plots untuk interpretasi clusters

### Classification Metrics
- **Accuracy**: Akurasi prediksi keseluruhan
- **Precision**: Ketepatan prediksi positif
- **Recall**: Kemampuan mendeteksi kelas positif
- **F1-Score**: Harmonic mean precision dan recall

## 🔍 Use Cases

Proyek ini dapat digunakan untuk:
- **Fraud Detection**: Identifikasi transaksi mencurigakan berdasarkan pola cluster
- **Customer Segmentation**: Pengelompokan nasabah untuk strategi marketing
- **Risk Assessment**: Evaluasi risiko berdasarkan pola transaksi
- **Anomaly Detection**: Deteksi transaksi yang tidak normal

## 👤 Author

**About Me!**
- GitHub: [@limm.](https://github.com/halimamrin312)
- LinkedIn: [limmm.](www.linkedin.com/in/halim-amrin)


## 📝 Catatan

- Dataset diambil dari Google Sheets (URL tersedia di notebook)
- Proyek ini merupakan submission untuk pembelajaran machine learning
- Implementasi mengikuti best practices dengan dokumentasi lengkap
- Code dapat di-reproduce dengan menjalankan notebook secara sequential

## 🔗 References

- scikit-learn documentation: https://scikit-learn.org/
- K-Means Clustering: https://scikit-learn.org/stable/modules/clustering.html#k-means
- Decision Trees: https://scikit-learn.org/stable/modules/tree.html
- Random Forests: https://scikit-learn.org/stable/modules/ensemble.html#forests-of-randomized-trees

---

**Note**: Pastikan menjalankan `Clustering.ipynb` terlebih dahulu sebelum `Klasifikasi.ipynb` karena klasifikasi menggunakan hasil dari clustering.
