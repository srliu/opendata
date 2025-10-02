# 🏫 Google Colab 讀取 OWID Energy Data 各種方法教學

這份教學彙整了在 Google Colab 讀取 `owid-energy-data.csv` 的各種常見方法，並用 Emoji 標註重點，讓你輕鬆找到最適合自己的方式！

---

## 1️⃣ 直接用 pandas + 網路連結讀取

最快速！不用下載檔案。

```python
import pandas as pd

url = "https://raw.githubusercontent.com/owid/energy-data/e93768587041dbaa2f0ea0b66af616b48c7e7364/owid-energy-data.csv"
df = pd.read_csv(url)
```
🌟 **優點**：不用下載，直接 DataFrame  
⚠️ **注意**：如果網址失效或連線慢會有影響

---

## 2️⃣ 用 wget 下載，再用 pandas 讀取

適合資料要重複使用，或想存本地檔案。

```python
!wget https://raw.githubusercontent.com/owid/energy-data/e93768587041dbaa2f0ea0b66af616b48c7e7364/owid-energy-data.csv

import pandas as pd
df = pd.read_csv("owid-energy-data.csv")
```
💾 **優點**：檔案可重複使用  
👀 **適合**：預計要多次分析

---

## 3️⃣ 用 curl 下載，再用 pandas 讀取

跟 wget 類似，只是工具不同。

```python
!curl -O https://raw.githubusercontent.com/owid/energy-data/e93768587041dbaa2f0ea0b66af616b48c7e7364/owid-energy-data.csv

import pandas as pd
df = pd.read_csv("owid-energy-data.csv")
```
🔁 **備選方案**：wget 被擋時可用 curl

---

## 4️⃣ 上傳本機檔案到 Colab

你有檔案在自己電腦時用這招！

```python
from google.colab import files
uploaded = files.upload()

import pandas as pd
df = pd.read_csv("owid-energy-data.csv")  # 根據你上傳的檔名
```
🖱️ **優點**：可直接選本地檔案上傳

---

## 5️⃣ 從 Google Drive 讀取

適合大檔案或多人共用。

```python
from google.colab import drive
drive.mount('/content/drive')

import pandas as pd
df = pd.read_csv('/content/drive/MyDrive/你的資料夾/owid-energy-data.csv')
```
☁️ **優點**：跟雲端硬碟同步  
👫 **適合**：團隊協作/大檔案

---

## 6️⃣ 用 requests 下載（進階）

可自訂 header 或需要程式化下載時。

```python
import requests

url = "https://raw.githubusercontent.com/owid/energy-data/e93768587041dbaa2f0ea0b66af616b48c7e7364/owid-energy-data.csv"
r = requests.get(url)
with open("owid-energy-data.csv", "wb") as f:
    f.write(r.content)

import pandas as pd
df = pd.read_csv("owid-energy-data.csv")
```
🤖 **適合**：自動化流程或自訂下載需求

---

## 7️⃣ pandas + StringIO 直接用網路內容（無本地存檔）

```python
import pandas as pd
import requests
from io import StringIO

url = "https://raw.githubusercontent.com/owid/energy-data/e93768587041dbaa2f0ea0b66af616b48c7e7364/owid-energy-data.csv"
response = requests.get(url)
df = pd.read_csv(StringIO(response.text))
```
⚡ **優點**：不用存檔，直接 DataFrame  
🔬 **適合**：臨時分析、pipeline 用

---

## 8️⃣ 用 gdown 下載 Google Drive 上的檔案

如果檔案在 Google Drive，且有分享連結 ID：

```python
!pip install gdown
!gdown --id <你的檔案ID> -O owid-energy-data.csv

import pandas as pd
df = pd.read_csv("owid-energy-data.csv")
```
📥 **適合**：用 Google Drive 分享大檔案

---

## 9️⃣ 讀取壓縮檔（如 zip/gz）【延伸用法】

如果檔案有壓縮，可直接用 pandas 讀：

```python
df = pd.read_csv("owid-energy-data.csv.zip")
# 或
df = pd.read_csv("owid-energy-data.csv.gz")
```
🗜️ **適合**：空間有限或來源提供壓縮檔

---

# 🎯 小結

| 方法         | 適合情境         | 優點             | 備註    |
|--------------|------------------|------------------|---------|
| pandas 網路  | 臨時分析/快速    | 無需下載         | 網址需正確 |
| wget/curl    | 多次分析/存檔    | 可重複利用       |         |
| 上傳         | 本機已有檔案     | 方便             |         |
| Google Drive | 團隊/大檔案      | 雲端同步         |         |
| requests等   | 需自訂流程       | 彈性高           |         |
| StringIO     | pipeline/臨時   | 不留檔案         |         |
| gdown        | Google Drive 分享| 下載大檔案       |         |
| 壓縮檔       | 空間有限         | 省空間           |         |

---

🎉 **選你最喜歡的方式開始分析吧！有問題歡迎隨時詢問！**
