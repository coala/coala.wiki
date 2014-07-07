To be extended.

| Package | Class/Feature     | Status      | UnitTests    | Note                       |
| ------- | ----------------- | ----------- | ------------ | -------------------------- |
|         |                   |             |              |                            |
| Build   | setup(.py)        | In Progress | None         |                            |
| Build   | UnitTests         | In Progress | Unneeded     | Problems with travis (1)   |
| Build   | i18n              | In Progress | None         | Works w/o installation     |
|         |                   |             |              |                            |
| Parsing | LineParser        | Completed   | Partial      |                            |
| Parsing | ConfParser        | Completed   | None         |                            |
| Parsing | CLIParser         | Completed   | None         |                            |
| Parsing | Parser            | Completed   | Unneeded (a) |                            |
| Parsing | ConfigFileManager | Inexistent  | None         |                            |
|         |                   |             |              |                            |
| Output  | Outputter         | Completed   | Unneeded (a) |                            |
| Output  | HtmlOutputter     | Completed   | None         |                            |
| Output  | HtmlWriter        | Completed   | None         |                            |
| Output  | LogFileOutputter  | Completed   | None         |                            |
| Output  | ConsoleOutputter  | Completed   | None         |                            |
|         |                   |             |              |                            |
| Results | Result            | In Progress | Unneeded (a) |                            |
| Results | LineResult        | In Progress | None         |                            |
| Results | OutputResult      | In Progress | None         |                            |
| Results | More to come?     | Inexistent  | None         |                            |

(a) This is an interface which is tested through inherited objects

(1) Unit test framework is ready and works locally for me (sils)