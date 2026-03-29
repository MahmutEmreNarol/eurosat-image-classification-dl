# EuroSAT Image Classification — DL
 
Uydu görüntülerini CNN ve Transfer Learning kullanarak sınıflandıran derin öğrenme projesi.  
Deep learning project classifying satellite images using CNN and Transfer Learning.
 
---
 
## Veri Seti / Dataset
 
[EuroSAT](https://www.kaggle.com/datasets/apollo2506/eurosat-dataset) — Sentinel-2 uydusundan alınan 10 farklı arazi örtüsü kategorisi içeren uydu görüntüleri.  
RGB formatında JPG/PNG görüntüler kullanıldı / RGB format JPG/PNG images used.
 
---
 
## Görevler / Tasks
 
### Task 0 — EDA
- Kategorilere göre görüntü sayısı analizi / Image count per category
- Örnek görüntü görselleştirmesi / Sample image visualization
 
### Task 1 — Transfer Learning (Feature Extraction)
Verilen bir uydu görüntüsü, hangi arazi türüne ait? / Given a satellite image, what land type is it?
- ResNet50 vs VGG16 karşılaştırması / Comparison
- Konvolüsyon katmanları donduruldu, sadece classifier yeniden eğitildi / Frozen backbone, retrained classifier
 
### Task 2 — Fine-Tuning (ResNet50)
3 farklı strateji karşılaştırıldı / 3 strategies compared:
 
| Strateji / Strategy | Test Accuracy |
|---|---|
| Partial Fine-Tuning | **96.2%** ✅ |
| Full Fine-Tuning | 94.8% |
| Frozen | 90.6% |
 
### Task 3 — Gerçek Dünya Testi / Real-World Test
Dataset dışındaki görüntülerle model test edildi / Model tested on out-of-distribution images.
 
---
 
## Stack
 
`Python` · `PyTorch` · `torchvision` · `matplotlib` · `Google Colab`
