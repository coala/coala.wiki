We need to:
* [ ] Parse CLI (CliParser, WIP?)
* [x] Parse settings (ConfParser, done)

For each section:
 * [x] Collect Filters (FilterCollector, done)
 * [ ] Retrieve needed settings and ask for missing settings (SettingsFiller, #87 )
 * [x] Save Settings if wanted (ConfWriter, done)
 * [ ] One of the processes (AnalyzerRunProcess, #87 )
 * [ ] Run all analyzers (ProcessSpawner, #87 )
 * [ ] Filter out results that affect only lines with noinspection comments for that filter (ResultFilter, concept needed)
 * [ ] Output results ordered (Outputter, TODO)

```
AnnotationResult
ProcessManager (Based on work present on new branch, manages a process pool)
CliParser
  SettingsManager
```
