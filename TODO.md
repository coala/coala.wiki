We need to:
* [ ] Parse CLI (CliParser, TODO)
* [ ] Parse settings (ConfParser, done)
For each section:
  * [ ] Collect Filters (FilterCollector, in review process)
  * [ ] Retrieve needed settings and ask for missing settings (SettingsFiller, TODO)
  * [ ] Save Settings if wanted (ConfWriter, done)
  * [ ] Run all filters (ProcessManager, TODO)
  * [ ] Output results ordered (TODO)

```
AnnotationResult
Collectors (in review process)
ProcessManager (Based on work present on new branch, manages a process pool)
CliParser
  SettingsManager
```
