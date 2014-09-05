# A Hello World Filter

```python
from coalib.analysers.LocalAnalyser import LocalAnalyser

class YourFilter(LocalAnalyzer):
    def __init__(self, *args):
        Analyzer.__init__(self, *args);

    def run_analyzer(self):
        self.debug_msg("Hello World!")
```