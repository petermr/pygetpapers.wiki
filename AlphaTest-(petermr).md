# Alpha test of pygetpapers (starting 2021-07-24)

Note: pygetpapers is well presented. This report is written with the future possibility of publishing the software in a scientific software journal/repository.
  
## metadata
* operator: Peter Murray-Rust, founder of ContentMine which sponsored `getpapers`
* background: heavy user of `getpapers` and starting to integrate `pygetpapers` into the `pyami system
* familiarity with `pygetpapers`: very substantial
* OS: MacOS 11.4

## strategy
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


### suggestions for additional docs
