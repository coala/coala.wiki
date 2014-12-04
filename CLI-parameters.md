Coala should offer sane parameters for the command line to enable users to control the programs flow gradually on and around the paths layed out by configuration files.

This is an overview over the cli parameters that should be offered by coala:  

|  Topic  |     Parameter     |-p |    Setting name     |nargs| help  
|---------|-------------------|:-:|---------------------|:---:|---
|Files    |--files            |-f |allowed_files        |  +  | Target files
|"        |--flat-dirs        |-D |flat_directories     |  +  | Target directories without sub directories
|"        |--rec-dirs         |-d |recursive_directories|  +  | Target directories with sub directories
|"        |--allowed          |-t |allowed_file_types   |  +  | Types of files to be checked
|"        |--forbidden        |-F |forbidden_file_types |  +  | Types of files not to be checked
|"        |--ignored          |-i |ignored_files        |  +  | Files to ignore
|"        |--ignored          |-p |ignored_dirs         |  +  | Directories to ignore
|Bears    |--bear-dirs        |-B |flat_bear_directories|  +  | Directories to look in for bears (flat)
|"        |--rec-bear-dirs    |-R |rec_bear_directories |  +  | Directories to look in for bears (recursive)
|"        |--bears            |-b |bears                |  +  | Names of bears to use
|"        |--ignored-bears    |-I |ignored_bears        |  +  | Names of bears not to use
|"        |--regex-bears      |-r |regex_bears          |  +  | Regular expressions matching bears to use
|Output   |--log              |-l |log_type             |  1  | Type of logging (console/txt/html)
|"        |--log-level        |-L |log_level            |  1  | Level of logging (err/warn/info/debug)
|"        |--output           |-o |output               |  1  | Output directory of log
|Config   |--config           |-c |config               |  +  | Config (default: .coalafile, ~/.coalafile)
|"        |--save             |-s |save                 |  ?  | Save changes to config? (arg for new config)
|Operation|--job-count        |-j |job_count            |  1  | Max. number of worker processes
|"        |--apply-changes    |-C |apply_changes        |  1  | Automatically apply changes? (yes/no/ask)
|Settings |{}                 |{} |{}                   |  *  | Set a setting as keyword argument: "Section.Setting=Value"

###Changelog:
 * [19.08.14] Fabian: proposed first example
 * [30.11.14] Lasse: changed analyzers to bears
 * [04.12.14] Lasse: split ignored_paths into dirs and files
 * [04.12.14] Lasse: split bear directories in recursive and flat ones
