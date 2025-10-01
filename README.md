# 聯邦學習專案

這是一個結合 LoRA（低秩適應）和 ResNet 模型的聯邦學習實作專案，使用 PyTorch 框架實現分散式訓練。

## 專案結構

```
├── __init__.py
├── centralized_last.py    # 中央化訓練實作的最新版本
├── centralized.py        # 中央化訓練實作
├── client.py            # 聯邦學習的客戶端實作
├── lora_linear.py       # LoRA 線性層實作
├── model_lora_resnet.py # 整合 LoRA 的 ResNet 模型
└── server.py           # 聯邦學習的伺服器端實作
```

## 組件說明

### 1. 伺服器端
- 位於 `server.py`
- 管理聯邦學習流程
- 協調多個客戶端
- 聚合模型更新

### 2. 客戶端
- 位於 `client.py`
- 處理本地訓練
- 與伺服器通訊
- 保護資料隱私

### 3. 模型架構
- `model_lora_resnet.py`: 整合 LoRA 的 ResNet 模型實作
- `lora_linear.py`: 客製化的 LoRA 線性層實作

### 4. 訓練方法
- `centralized.py`: 傳統中央化訓練方法
- `centralized_last.py`: 改進版本的中央化訓練

## 環境需求

### 主要框架
- Python 3.9+
- PyTorch
- torchvision (用於 ResNet 模型)

### 聯邦學習相關套件
- torch.distributed (PyTorch 分散式訓練)
- Flower (可選，用於簡化聯邦學習實現)
- PySyft (可選，用於增強隱私保護)

### 模型相關套件
- transformers (用於 LoRA 實現)
- timm (可選，提供額外的模型架構)

## 使用說明

1. 環境設置：
```bash
pip install torch torchvision transformers
```

2. 執行方式：
- 啟動伺服器：執行 `server.py`
- 啟動客戶端：執行 `client.py`
- 中央化訓練測試：執行 `centralized.py`

詳細的配置和使用說明請參考各 Python 檔案中的註解。

備註：此專案實現了基於 PyTorch 的聯邦學習框架，整合了 LoRA 技術來實現高效且保護隱私的分散式機器學習。