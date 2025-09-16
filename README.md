# Assignment #5 - Residual Network (CIFAR-10)

本專案為「機器學習概論」課程的第 5 次作業，目標是基於 **Residual Network (ResNet)** 架構，於 **CIFAR-10 資料集**上進行影像分類，並比較與 **VGG 模型**的效能差異。

---

## 📂 專案結構
- `HW5_ResNet.ipynb`  
  主程式，於 Google Colab 撰寫與執行。
- `Assignment #5.pdf`  
  書面作業報告，包含實驗過程、模型比較與結果分析。
- `HW5 Residual Network.pdf`  
  作業需求與指引。

---

## 🧑‍💻 功能特色
1. **Residual Network 架構實作**  
   - 包含 `identity_block` 與 `convolutional_block`，支援捷徑連接。  
   - 模型深度：64 層 (Conv、BN、ReLU、Pooling、FC)。

2. **訓練策略**  
   - **Data Augmentation**：旋轉、平移、水平翻轉。  
   - **Learning Rate Schedule**：epoch > 70 時學習率從 0.001 降至 0.0001。  
   - **Go Deep**：於 Stage2~Stage4 增加多層 residual block。

3. **最佳模型表現**  
   - 訓練 100 epoch（batch size = 32）。  
   - 測試集分類準確率：**91.4%**。  
   - loss 值：**0.3799**。  
   - 相比 VGG (85%)，ResNet 在深層網路上具更佳效能。

---

## 📊 模型比較
| 模型 | 準確率 | 優點 | 缺點 |
|------|--------|------|------|
| VGG16 (作業 4) | ~85% | 結構簡單、易上手 | 參數量大、梯度消失問題 |
| ResNet (本作業) | ~91.4% | 可解決深層退化、較高準確率 | 訓練時間長、結構複雜 |

---

## 📦 執行環境
- **Google Colab** (Python 3.10, TensorFlow/Keras)
- **Dataset**: CIFAR-10 (50,000 train / 10,000 test)

---

## 🚀 使用方式
1. 開啟 Google Colab 並上傳 `HW5_ResNet.ipynb`。
2. 下載並載入 CIFAR-10 dataset。
3. 執行整份 Notebook，即可進行訓練與測試。

---

## 📚 參考資料
- 課堂講義 L8、L9  
- [Deep Residual Learning for Image Recognition (He et al., 2015)](https://arxiv.org/abs/1512.03385)  
- [Keras Learning Rate Scheduler](https://keras.io/api/callbacks/learning_rate_scheduler/)  
- ChatGPT 輔助解釋與程式修改  
- [深度學習 ResNet 介紹 (Medium)](https://medium.com/@hupinwei/%E6%B7%B1%E5%BA%A6%E5%AD%B8%E7%BF%92-resnet%E4%B9%8B%E6%AE%98%E5%B7%AE%E5%AD%B8%E7%BF%92-f3ac36701b2f)  

---

## ✨ 成果
- ResNet 的測試準確率 **91.4%**，優於 VGG 模型。  
- 證實 **Residual Block** 能有效解決深層網路退化問題。  

