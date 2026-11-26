# Google Colab Copy-Paste Cells (Step-by-Step)

Copy and paste each cell one by one into separate cells in Google Colab.

---

## Step 2: Basic Libraries & Google Drive Mount

### Cell 1: Import Basic Libraries
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

### Cell 2: Mount Google Drive
```python
from google.colab import drive
drive.mount('/content/drive')
```

### Cell 3: Set Dataset Path
```python
dataset_path = "/content/drive/MyDrive/AI Lab/AI_Thesis/PhiUSIIL_Phishing_URL_Dataset.csv"
print("Dataset path:", dataset_path)
```
