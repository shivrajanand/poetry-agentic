# Mapping Meter-Specific Prompts

## 1. Using Pandas

```python
import json

with open("Files/meter_prompts.json", "r", encoding="utf-8") as f:
    meter_prompt_map = json.load(f)

x["prompt"] = x["meter_cd"].map(meter_prompt_map)

# Check if each of the 10 meters has exactly one unique prompt
x.groupby("meter_cd")["prompt"].nunique()
```

## 2. Using Hugging Face Datasets

```python
import json
from datasets import load_dataset

with open("Files/meter_prompts.json", "r", encoding="utf-8") as f:
    meter_prompt_map = json.load(f)

dataset = load_dataset(
    "csv",
    data_files="Files/poetry_data.csv"
)["train"]

# Map prompts to meter_cd
dataset = dataset.map(
    lambda example: {
        "prompt": meter_prompt_map.get(example["meter_cd"])
    }
)
```

## 3. Validation

Check whether each meter has exactly one unique prompt.

```python
from collections import defaultdict

meter_prompts = defaultdict(set)

for row in dataset:
    meter_prompts[row["meter_cd"]].add(row["prompt"])

for meter, prompts in meter_prompts.items():
    print(meter, len(prompts))
```

**Expected result:** Each of the 10 meters should have a unique prompt count of `1`.