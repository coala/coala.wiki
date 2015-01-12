Coala should offer sane parameters for the command line to enable users to control the programs flow gradually on and around the paths layed out by configuration files.

This is an overview over the cli parameters that should be offered by coala:  

|  Topic  |     Parameter     |-p | Setting name |nargs| help  
|---------|-------------------|:-:|--------------|:---:|---
|Files    |--files            |-f |files         |  +  | Target files
|"        |--files-regex      |-r |files_regex   |  +  | Regex for additional target files
|"        |--flat-dirs        |-d |flat_dirs     |  +  | Target directories without sub directories
|"        |--rec-dirs         |-D |rec_dirs      |  +  | Target directories with sub directories
|"        |--ignored-dirs     |-i |ignored_dirs  |  +  | Directories to ignore
|Bears    |--flat-bear-dirs   |-F |flat_bear_dirs|  +  | Directories to look in for bears (flat)
|"        |--rec-bear-dirs    |-B |rec_bear_dirs |  +  | Directories to look in for bears (recursive)
|"        |--ignored-bear-dirs|-I |ignored_bear_dirs|  +  | Directories to ignore for bears
|"        |--bears            |-b |bears         |  +  | Names of bears to use
|"        |--bears-regex      |-R |bears_regex   |  +  | Regular expressions matching bears to use
|Output   |--log              |-l |log_type      |  1  | Type of logging (console/any filename)
|"        |--log-level        |-L |log_level     |  1  | Level of logging (debug/warning/error)
|"        |--output           |-o |output        |  1  | Type of output (console/any filename)
|Config   |--config           |-c |config        |  +  | Config (default: .coalafile, ~/.coalafile)
|"        |--save             |-s |save          |  ?  | Save changes to config (arg for new config), this setting will not be saved!
|"        |<none>             |   |save_always   |  ?  | Save changes to config (arg for new config)
|Operation|--job-count        |-j |job_count     |  1  | Max. number of worker processes
|"        |--apply-changes    |-a |apply_changes |  1  | Automatically apply changes? (yes/no/ask)
|Settings |--setting          |-S |{}            |  *  | Set settings as keyword argument: Section.Setting=Value"