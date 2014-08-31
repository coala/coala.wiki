We need to:
* [ ] Parse CLI (CliParser, WIP)
* [x] Parse settings (ConfParser, done)

For each section:
 * [ ] Collect Filters (FilterCollector, in review process)
 * [ ] Retrieve needed settings and ask for missing settings (SettingsFiller, TODO)
 * [x] Save Settings if wanted (ConfWriter, done)
 * [ ] Run all filters (ProcessManager, TODO)
 * [ ] Filter out results that affect only lines with noinspection comments for that filter (ResultFilter, TODO)
 * [ ] Output results ordered (TODO, Outputter)

```
AnnotationResult
Collectors (in review process)
ProcessManager (Based on work present on new branch, manages a process pool)
CliParser
  SettingsManager
```
