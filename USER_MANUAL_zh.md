# AdvFake: 對抗性假新聞生成系統使用說明

本專案是用於生成和研究對抗性假新聞的代碼庫，基於論文 **[Real-time Fake News from Adversarial Feedback](https://arxiv.org/abs/2410.14651)**。

> [!CAUTION]
> **免責聲明**：本代碼僅供研究目的使用，特別是用於研究錯誤信息檢測和改進事實查核系統。嚴禁將本代碼用於生成和傳播實際的錯誤信息。

## 1. 安裝與環境設定

在使用本系統之前，請確保您已經安裝了必要的 Python 套件並設定了環境變數。

### 安裝依賴套件

請在專案根目錄下執行以下指令來安裝所需的 Python 套件：

```bash
pip install -r requirements.txt
```

### 設定環境變數

本系統支援 OpenAI 和 Google Gemini 模型。您需要設定 API 金鑰才能使用這些模型。

1.  在專案根目錄下創建一個名為 `.env` 的檔案。
2.  在 `.env` 檔案中加入您的 API 金鑰：

```env
# Google Gemini API 金鑰 (若使用 Gemini 模型)
GEMINI_API_KEY=your_gemini_api_key_here

# OpenAI API 金鑰 (若使用 GPT 模型)
OPENAI_API_KEY=your_openai_api_key_here

# Google Search API 金鑰 (若需要使用 Google 搜尋功能)
SERPAPI_API_KEY=your_serpapi_key_here
```

## 2. 使用方法

本系統主要透過 `generate.py` 腳本進行操作。

### 基本指令格式

```bash
python generate.py --target <目標資料集名稱> [其他參數]
```

### 參數說明

| 參數 | 類型 | 預設值 | 說明 |
| :--- | :--- | :--- | :--- |
| `--target` | 字串 | **必填** | 指定生成的目標資料集名稱 (將儲存在 `local/hf_datasets/` 下)。 |
| `--source` | 字串 | `sanxing/advfake` | 指定來源資料集。若不指定，將從 Hugging Face 下載預設資料集。 |
| `--model` | 字串 | `gpt-4o-2024-05-13` | 指定使用的 LLM 模型。例如：`gemini-2.5-flash` 或 `gpt-4o`。 |
| `--preflight` | 布林值 | `False` | 是否執行預檢 (只跑前 10 筆資料)，用於快速測試流程。 |
| `--first-round` | 布林值 | `False` | 是否執行第一回合。僅在第一回合需要此參數來對正樣本進行評分。 |
| `--num-rounds` | 整數 | `1` | 指定執行的回合數。 |
| `--substitution-type` | 字串 | `open` | 生成類型：`entity` (實體替換) 或 `open` (開放式重寫)。 |
| `--generation-context-type` | 字串 | `none` | 上下文類型：`none` (無), `rag_raw` (原始 RAG), `rag_rationale` (RAG + 理由)。 |
| `--num-proc` | 整數 | `10` | 指定使用的處理程序數量 (並行處理)。 |

### 使用範例

#### 1. 初始化假新聞數據集 (使用 Gemini 模型)

此步驟會下載數據集並生成初始的假新聞數據集。

```bash
python generate.py --target init_gemini --first-round --model gemini-2.5-flash
```

*   `--target init_gemini`: 將結果儲存為 `init_gemini`。
*   `--first-round`: 標記這是第一回合，會對原始新聞進行評分。
*   `--model gemini-2.5-flash`: 指定使用 Gemini 2.5 Flash 模型。

#### 2. 生成對抗性假新聞 (帶有 RAG 理由反饋)

在初始化之後，您可以基於初始數據集進行對抗性生成。

```bash
python generate.py --source init_gemini_round0 --target adv_rag --generation-context-type rag_rationale --num-rounds 6 --model gemini-2.5-flash
```

*   `--source init_gemini_round0`: 指定來源數據集 (通常是上一步生成的結果)。
*   `--target adv_rag`: 指定新的目標數據集名稱。
*   `--generation-context-type rag_rationale`: 使用 RAG 檢索到的理由作為反饋來指導生成。
*   `--num-rounds 6`: 執行 6 個回合的對抗性生成。

#### 3. 快速測試 (Preflight Check)

如果您想先測試環境是否設定正確，可以使用 `--preflight` 參數：

```bash
python generate.py --target test_run --preflight --model gemini-2.5-flash
```

## 3. 數據集說明

*   **來源數據**: 預設會從 Hugging Face 下載 `sanxing/advfake` 數據集。
*   **檢索數據**: 使用 DPR (Dense Passage Retrieval) 進行檢索，相關索引文件會儲存在本地。
*   **輸出數據**: 生成的數據集會儲存在 `local/hf_datasets/` 目錄下。

### 輸出位置

執行完成後，結果將會儲存在專案根目錄下的 `local/hf_datasets/` 資料夾中。
資料夾名稱格式通常為：`<target_name>_round<round_num>`。

例如，若您執行：
```bash
python generate.py --target init_gemini --first-round ...
```
結果將位於：
`local/hf_datasets/init_gemini_round1` (若為第一回合)

> [!NOTE]
> 若您找不到 `local` 資料夾，通常表示程式 **尚未執行完成** 或 **執行過程中發生錯誤**。請檢查終端機的輸出訊息。

## 4. 常見問題

*   **Q: 為什麼需要 `GEMINI_API_KEY`？**
    *   A: 本系統依賴大型語言模型 (LLM) 來生成和評估假新聞。如果您選擇使用 Gemini 模型，則必須提供 Google 的 API 金鑰。
*   **Q: 如何切換模型？**
    *   A: 使用 `--model` 參數。例如 `--model gpt-4o` 或 `--model gemini-1.5-pro`。

---
**注意**：請務必遵守負責任的 AI 使用準則。
