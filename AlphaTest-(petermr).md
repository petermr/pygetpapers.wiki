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

"The main medium of its interaction with users is through a command-line interface.", [insert: "but is it also available in prototype in `pyami` through a GUI`

Add: 
"pyami can be used iteratively, e.g. by building term-lists which refine the query from initial downloads"

#### 7. Usage
Add: Note that some commands 

### suggestions for additional docs
