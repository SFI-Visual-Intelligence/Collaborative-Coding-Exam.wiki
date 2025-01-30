Welcome to the Collaborative-Coding-Exam wiki!

We are deciding on a project structure.

Currently we think a structure like the one below looks good:

## Contributing

We try to first PR to the `test` branch, then from `test` branch open PR to `main` branch.


## Project structure

```
We are deciding on a project structure.

Currently we think a structure like the one below looks good:

```sh
doc/
src/
	utils/
		metrics.py or metrics/
		models.py or models/
	data/
		MNIST/
		SVHN/
		USPS/
		etc../
	results/
	experiments/
```

### Metrics

```python
import torch.nn as nn


class MyMetric(nn.Module):
	def __init__(self, ...):
		super().__init__()
		...

	def forward(self, x):
		x_copy = x.copy()
		...
		return x_copy
```

### Datasets
```python
from torch.utils.data import Dataset

class MyDataset(Dataset):
	def __init__(self, ...):
		super().__init__()
                # Fetch data or check if data exists
		...

	def __len__(self):
		return

	def __getitem__(self, id):
		return
```