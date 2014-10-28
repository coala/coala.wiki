We need to:
* [ ] Parse CLI (CliParser, WIP)
* [x] Parse settings (ConfParser, done)
* [ ] Manage parsers (SettingsManager, TODO)

For each section:
 * [x] Collect Filters (FilterCollector, done)
 * [x] Retrieve needed settings and ask for missing settings (SettingsFiller, done)
 * [x] Save Settings if wanted (ConfWriter, done)
 * [x] One of the processes (BearRunner, done)
 * [x] Run all analyzers (ProcessSpawner, done)
 * [ ] Output results ordered (Outputter, TODO)

```
AnnotationResult
CliParser
  SettingsManager
```
