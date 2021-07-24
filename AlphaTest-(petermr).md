# Alpha test of pygetpapers (starting 2021-07-24)

Note: pygetpapers is well presented. This report is written with the future possibility of publishing the software in a scientific software journal/repository.
  
## metadata
* operator: Peter Murray-Rust, founder of ContentMine which sponsored `getpapers`
* background: heavy user of `getpapers` and starting to integrate `pygetpapers` into the `pyami system
* familiarity with `pygetpapers`: very substantial
* OS: MacOS 11.4
* Python 3.8 (as 3.9 is incompatible with `PyCharm`)

## strategy
* philosophy: acceptance test combined with academic review
* to comment on the documentation
* to install the system
* to test a given query+download on all supported repos
* to deliberately challenge the system with extreme requests (to mimic possible misunderstandings).

## documentation 

### comments on existing documentation
#### 1. What is pygetpapers:

Add:
"pygetpapers aims to provide a consistent query interface over several repositories, abstracting the syntax of dates, hits, quoting. This isn't always possible. Some repositories have currently unique commands (e.g `synonyms` in EPMC)."
[Ayush , please annotate unique commands in the docs.]

"The main medium of its interaction with users is through a command-line interface.", [insert: "but is it also available in prototype in `pyami` through a GUI"].

Add: 
"pyami can be used iteratively, e.g. by building term-lists which refine the query from initial downloads"

#### 7. Usage
Add: "Note that some commands are repository-specific. They may reference specific actions, or use a range of repository commands, often by using a dictionary-like structure with repository key-value pairs".

config file: [Please give details of this. purpose, syntax, keywords , location. Is it only for saved queries?

##### General: detailed descriptions of some options should be created in separate doc files [a NOTES.md, or even one for specific issues], and not overburden the keyword description (see some UNIX tool descriptions). Thus "query" could be:

##### query string
query string transmitted to repository API. Eg. "Artificial Intelligence" or "Plant Parts". 

                        escape special characters within the quotes, use backslash. In case of nested/Boolean quotes, ensure
                        that the initial quotes are double and the quotes inside are single. See [NOTES.md#query...] for examples. Dates should be 
queried using `startdate` and `enddate`. [Ayush, are there other abstractions here, e.g. fulltext-availability, license, sections, etc.]
 
##### output
directory name is missing. 

##### references
[I think these are EPMC-specific]. Add "specialist search option". ["See DOCS", which would point to a URL in EPMC]

##### citations
Also EPMC-only? 

##### restart
Don't use "the json". Give the precise name.
"Reads `eumpc_results.json` metadata from previous run/s and downloads [WHAT PRECISELY?]  Does it only download XML? 

##### update 
name "metadata json file"

##### onlyquery
Give filenames.

##### makehtml and makecsv
"Stores" => "outputs"

##### synonym
[EPMC only]. Adds inbuilt synonyms to the query string [NOTE]

##### start/end date
"Gives" => "selects"

##### terms
Reads a comma-separated TERMS file with a list of additional terms to be OR'ed into the query. [See SNOWBALL.md]

##### api
I think EPMC don't like the abbreviation EUPMC.

##### filter
[API-dependent]
A list of key-value pairs listed in the search site API (currently unchecked) to be added to the query.

***I will now test these ***

### Installation

Decided to uninstall and then reinstall

````
(base) pm286macbook:pyami pm286$ pip uninstall pygetpapers
Found existing installation: pygetpapers 0.0.6.3
Uninstalling pygetpapers-0.0.6.3:
  Would remove:
    /opt/anaconda3/bin/pygetpapers
    /opt/anaconda3/lib/python3.8/site-packages/pygetpapers-0.0.6.3.dist-info/*
    /opt/anaconda3/lib/python3.8/site-packages/pygetpapers/*
Proceed (y/n)? y
  Successfully uninstalled pygetpapers-0.0.6.3
(base) pm286macbook:pyami pm286$ pip install git+git://github.com/petermr/pygetpapers
Collecting git+git://github.com/petermr/pygetpapers
  Cloning git://github.com/petermr/pygetpapers to /private/var/folders/ft/7j605bsd10l0ftqygyxjjflh0000gq/T/pip-req-build-qqe1d94g
  Running command git clone -q git://github.com/petermr/pygetpapers /private/var/folders/ft/7j605bsd10l0ftqygyxjjflh0000gq/T/pip-req-build-qqe1d94g
Requirement already satisfied: requests in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (2.20.0)
Requirement already satisfied: pandas in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (1.2.0)
Requirement already satisfied: lxml in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (4.6.2)
Requirement already satisfied: xmltodict in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (0.12.0)
Requirement already satisfied: configargparse in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (1.4)
Requirement already satisfied: habanero in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (0.7.4)
Requirement already satisfied: arxiv in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (1.2.0)
Requirement already satisfied: dict2xml in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (1.7.0)
Requirement already satisfied: tqdm in /opt/anaconda3/lib/python3.8/site-packages (from pygetpapers==0.0.7.1) (4.49.0)
Collecting coloredlogs
  Downloading coloredlogs-15.0.1-py2.py3-none-any.whl (46 kB)
     |████████████████████████████████| 46 kB 1.5 MB/s 
Requirement already satisfied: feedparser in /opt/anaconda3/lib/python3.8/site-packages (from arxiv->pygetpapers==0.0.7.1) (6.0.8)
Collecting humanfriendly>=9.1
  Downloading humanfriendly-9.2-py2.py3-none-any.whl (86 kB)
     |████████████████████████████████| 86 kB 3.7 MB/s 
Requirement already satisfied: sgmllib3k in /opt/anaconda3/lib/python3.8/site-packages (from feedparser->arxiv->pygetpapers==0.0.7.1) (1.0.0)
Requirement already satisfied: urllib3<1.25,>=1.21.1 in /opt/anaconda3/lib/python3.8/site-packages (from requests->pygetpapers==0.0.7.1) (1.24.3)
Requirement already satisfied: certifi>=2017.4.17 in /opt/anaconda3/lib/python3.8/site-packages (from requests->pygetpapers==0.0.7.1) (2020.6.20)
Requirement already satisfied: chardet<3.1.0,>=3.0.2 in /opt/anaconda3/lib/python3.8/site-packages (from requests->pygetpapers==0.0.7.1) (3.0.4)
Requirement already satisfied: idna<2.8,>=2.5 in /opt/anaconda3/lib/python3.8/site-packages (from requests->pygetpapers==0.0.7.1) (2.7)
Requirement already satisfied: pytz>=2017.3 in /opt/anaconda3/lib/python3.8/site-packages (from pandas->pygetpapers==0.0.7.1) (2020.1)
Requirement already satisfied: python-dateutil>=2.7.3 in /opt/anaconda3/lib/python3.8/site-packages (from pandas->pygetpapers==0.0.7.1) (2.8.1)
Requirement already satisfied: numpy>=1.16.5 in /opt/anaconda3/lib/python3.8/site-packages (from pandas->pygetpapers==0.0.7.1) (1.19.1)
Requirement already satisfied: six>=1.5 in /opt/anaconda3/lib/python3.8/site-packages (from python-dateutil>=2.7.3->pandas->pygetpapers==0.0.7.1) (1.15.0)
Building wheels for collected packages: pygetpapers
  Building wheel for pygetpapers (setup.py) ... done
  Created wheel for pygetpapers: filename=pygetpapers-0.0.7.1-py3-none-any.whl size=36161 sha256=62d3d9f28bc659ab9fc1bcb48153578b9ff620694bdb442a3ab3fb5079972af3
  Stored in directory: /private/var/folders/ft/7j605bsd10l0ftqygyxjjflh0000gq/T/pip-ephem-wheel-cache-rkd5_4kk/wheels/ba/0b/2b/8b106dfd2ba44ce9bf97af89862b616347b83d87e3bf2f6ed5
Successfully built pygetpapers
Installing collected packages: humanfriendly, coloredlogs, pygetpapers
Successfully installed coloredlogs-15.0.1 humanfriendly-9.2 pygetpapers-0.0.7.1
````

### verify installation
````
(base) pm286macbook:pyami pm286$ pygetpapers
usage: pygetpapers [-h] [--config CONFIG] [-v] [-q QUERY] [-o OUTPUT] [--save_query] [-x] [-p] [-s]
                   [-z] [--references REFERENCES] [-n] [--citations CITATIONS] [-l LOGLEVEL]
                   [-f LOGFILE] [-k LIMIT] [-r RESTART] [-u UPDATE] [--onlyquery] [-c] [--makehtml]
                   [--synonym] [--startdate STARTDATE] [--enddate ENDDATE] [--terms TERMS]
                   [--api API] [--filter FILTER]

Welcome to Pygetpapers version 0.0.7.1. -h or --help for help

optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG       config file path to read query for pygetpapers
  -v, --version         output the version number
  -q QUERY, --query QUERY
                        query string transmitted to repository API. Eg. "Artificial Intelligence" or
                        "Plant Parts". To escape special characters within the quotes, use
                        backslash. Incase of nested quotes, ensure that the initial quotes are
                        double and the qutoes inside are single. For eg: `'(LICENSE:"cc by" OR
                        LICENSE:"cc-by") AND METHODS:"transcriptome assembly"' ` is wrong. We should
                        instead use `"(LICENSE:'cc by' OR LICENSE:'cc-by') AND
                        METHODS:'transcriptome assembly'"`
  -o OUTPUT, --output OUTPUT
                        output directory (Default: Folder inside current working directory named )
  --save_query          saved the passed query in a config file
  -x, --xml             download fulltext XMLs if available or save metadata as XML
  -p, --pdf             download fulltext PDFs if available (only eupmc and arxiv supported)
  -s, --supp            download supplementary files if available (only eupmc supported)
  -z, --zip             download files from ftp endpoint if available (only eupmc supported)
  --references REFERENCES
                        Download references if available. (only eupmc supported)Requires source for
                        references (AGR,CBA,CTX,ETH,HIR,MED,PAT,PMC,PPR).
  -n, --noexecute       report how many results match the query, but don't actually download
                        anything
  --citations CITATIONS
                        Download citations if available (only eupmc supported). Requires source for
                        citations (AGR,CBA,CTX,ETH,HIR,MED,PAT,PMC,PPR).
  -l LOGLEVEL, --loglevel LOGLEVEL
                        Provide logging level. Example --log warning
                        <<info,warning,debug,error,critical>>, default='info'
  -f LOGFILE, --logfile LOGFILE
                        save log to specified file in output directory as well as printing to
                        terminal
  -k LIMIT, --limit LIMIT
                        maximum number of hits (default: 100)
  -r RESTART, --restart RESTART
                        Reads the json and makes the xml files. Takes the path to the json as the
                        input (only eupmc supported)
  -u UPDATE, --update UPDATE
                        Updates the corpus by downloading new papers. Takes the path of metadata
                        json file of the orignal corpus as the input. Requires -k or --limit (If not
                        provided, default will be used) and -q or --query (must be provided) to be
                        given. Takes the path to the json as the input.
  --onlyquery           Saves json file containing the result of the query in storage. (only eupmc
                        supported)The json file can be given to --restart to download the papers
                        later.
  -c, --makecsv         Stores the per-document metadata as csv.
  --makehtml            Stores the per-document metadata as html.
  --synonym             Results contain synonyms as well.
  --startdate STARTDATE
                        Gives papers starting from given date. Format: YYYY-MM-DD
  --enddate ENDDATE     Gives papers till given date. Format: YYYY-MM-DD
  --terms TERMS         Location of the txt file which contains terms serperated by a comma which
                        will beOR'ed among themselves and AND'ed with the query
  --api API             API to search [eupmc, crossref,arxiv,biorxiv,medrxiv,rxivist] (default:
                        eupmc)
  --filter FILTER       filter by key value pair (only crossref supported)
````

### Query test
* created test directory in `pygetpapers/usertests/petermr` (https://github.com/petermr/pygetpapers/usertests/petermr)
* example queries based on terpene synthases (TPSdd) which give 10-50 hits
* comparison with manual query on EPMC site, and `getpapers 0.4.17` and `pygetpapers`

**It's critical that `getpapers` and `pygetpapers` behave identically - currently they don't. This will confuse people badly.**

#### manual query on EPMC site
* TPS20 (or "TPS20" or 'TPS20') gave 28 hits
* checking "free to read" reduced this to 25
* checking "free to read and use" reduced this to 20

#### getpapers
* `-q TPS20 -a` (or `-q "TPS20" -a` or `-q 'TPS20' -a`) gave 28 hits
* `-q TPS20` (or `-q "TPS20"` or `-q 'TPS20'`) gave 20 hits

#### pygetpapers
* all available papers 
````
pygetpapers -q TPS20 -n -a
usage: pygetpapers [-h] [--config CONFIG] [-v] [-q QUERY] [-o OUTPUT] [--save_query] [-x] [-p] [-s] [-z] [--references REFERENCES] [-n]
                   [--citations CITATIONS] [-l LOGLEVEL] [-f LOGFILE] [-k LIMIT] [-r RESTART] [-u UPDATE] [--onlyquery] [-c] [--makehtml]
                   [--synonym] [--startdate STARTDATE] [--enddate ENDDATE] [--terms TERMS] [--api API] [--filter FILTER]
pygetpapers: error: unrecognized arguments: -a
````


* default papers
````
(base) pm286macbook:petermr pm286$ pygetpapers -q TPS20 -n
INFO: Final query is TPS20
INFO: Total number of hits for the query are 28
````
**It appears that her default is all papers (i.e. no checks on EPMC site)**

**How to get just the Open Access papers??**

* quoting appears to be optional
````
(base) pm286macbook:petermr pm286$ pygetpapers -q "TPS20" -n
INFO: Final query is TPS20
INFO: Total number of hits for the query are 28
(base) pm286macbook:petermr pm286$ pygetpapers -q 'TPS20' -n
INFO: Final query is TPS20
INFO: Total number of hits for the query are 28
````

#### booleans
````
(base) pm286macbook:petermr pm286$ pygetpapers -q 'TPS20' -n
INFO: Final query is TPS20
INFO: Total number of hits for the query are 28
(base) pm286macbook:petermr pm286$ pygetpapers -q '(TPS20) and (TPS21)' -n
INFO: Final query is (TPS20) and (TPS21)
INFO: Total number of hits for the query are 9
(base) pm286macbook:petermr pm286$ pygetpapers -q '(TPS20) NOT (TPS21)' -n
INFO: Final query is (TPS20) NOT (TPS21)
INFO: Total number of hits for the query are 19
(base) pm286macbook:petermr pm286$ pygetpapers -q '(TPS20) OR (TPS21)' -n
INFO: Final query is (TPS20) OR (TPS21)
INFO: Total number of hits for the query are 106
(base) pm286macbook:petermr pm286$ pygetpapers -q '(TPS21)' -n
INFO: Final query is (TPS21)
INFO: Total number of hits for the query are 87
(base) pm286macbook:petermr pm286$ pygetpapers -q '(TPS21) NOT (TPS20)' -n
INFO: Final query is (TPS21) NOT (TPS20)
INFO: Total number of hits for the query are 78
````
These are all consistent






### suggestions for additional docs
