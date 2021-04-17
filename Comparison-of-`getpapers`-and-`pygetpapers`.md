`getpapers` and `pygetpapers` will continue to be used interchangeably for some time. It's important that:
* the differences are minor
* the differences are documented

The searches `covid20` and `ebola1` give small numbers of hits (currently <10) and are unlikely to change very rapidly. They are probably misprints or incorrect names.

# getpapers
```
getpapers -q ebola1 -a -x -o ebola1g
info: Searching using eupmc API
(node:61796) Warning: Accessing non-existent property 'padLevels' of module exports inside circular dependency
(Use `node --trace-warnings ...` to show where the warning was created)
info: Found 10 results
warn: This version of getpapers wasn't built with this version of the EuPMC api in mind
warn: getpapers EuPMCVersion: 5.3.2 vs. 6.5 reported by api
Retrieving results [==============================] 100% (eta 0.0s)
info: Done collecting results
info: Saving result metadata
info: Full EUPMC result metadata written to eupmc_results.json
info: Individual EUPMC result metadata records written
info: Extracting fulltext HTML URL list (may not be available for all articles)
info: Fulltext HTML URL list written to eupmc_fulltext_html_urls.txt
warn: Article with pmcid "PMC7822617" was not Open Access (therefore no XML)
warn: Article with doi "10.2139/ssrn.3640311 did not have a PMCID (therefore no XML)
warn: Article with doi "10.1101/2020.03.29.014209 did not have a PMCID (therefore no XML)
warn: Article with doi "10.21203/rs.3.rs-29546/v1 did not have a PMCID (therefore no XML)
info: Got XML URLs for 6 out of 10 results
info: Downloading fulltext XML files
Downloading files [==============================] 100% (6/6) [0.0s elapsed, eta 0.0]
info: All downloads succeeded!
```
gives:
```
tree ebola1g/
ebola1g/
├── 10.1101
│   └── 2020.03.29.014209
│       └── eupmc_result.json
├── 10.21203
│   └── rs.3.rs-29546
│       └── v1
│           └── eupmc_result.json
├── 10.2139
│   └── ssrn.3640311
│       └── eupmc_result.json
├── PMC4339239
│   ├── eupmc_result.json
│   └── fulltext.xml
├── PMC4493273
│   ├── eupmc_result.json
│   └── fulltext.xml
├── PMC4587849
│   ├── eupmc_result.json
│   └── fulltext.xml
├── PMC5630589
│   ├── eupmc_result.json
│   └── fulltext.xml
├── PMC7130407
│   ├── eupmc_result.json
│   └── fulltext.xml
├── PMC7436544
│   ├── eupmc_result.json
│   └── fulltext.xml
├── PMC7822617
│   └── eupmc_result.json
├── eupmc_fulltext_html_urls.txt
└── eupmc_results.json

14 directories, 18 files
```
