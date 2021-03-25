`Install the software from scratch.`
`Make a simple query. Use the exisiting documentation to guide your way.`
`Now download pdfs and make csv files for a query.`
`Try to see what --restart does.`
`Update an existing corpus ( Read the documentation to find the command which does that).`
`Try to change log levels.`
`Save logs in a file.`


Current Help of Pygetpapers:

  -h, --help            show this help message and exit
  -v, --version         output the version number
  -q QUERY, --query QUERY
                        query string transmitted to repository API. Eg.
                        'Artificial Intelligence' or 'Plant Parts'. To escape
                        special characters within the quotes, use backslash.
                        The query to be quoted in either single or double
                        quotes.
  -o OUTPUT, --output OUTPUT
                        output directory (Default: current working directory)
  -x, --xml             download fulltext XMLs if available
  -p, --pdf             download fulltext PDFs if available
  -s, --supp            download supplementary files if available
  --references REFERENCES
                        Download references if available. Requires source for
                        references (AGR,CBA,CTX,ETH,HIR,MED,PAT,PMC,PPR).
  -n, --noexecute       report how many results match the query, but don't
                        actually download anything
  --citations CITATIONS
                        Download citations if available. Requires source for
                        citations (AGR,CBA,CTX,ETH,HIR,MED,PAT,PMC,PPR).
  -l LOGLEVEL, --loglevel LOGLEVEL
                        Provide logging level. Example --log warning
                        <<info,warning,debug,error,critical>>', default='info'
  -f LOGFILE, --logfile LOGFILE
                        save log to specified file in output directory as well
                        as printing to terminal
  -k LIMIT, --limit LIMIT
                        maximum number of hits (default: 100)
  -r RESTART, --restart RESTART
                        Reads the json and makes the xml files. Takes the path
                        to the json as the input
  -u UPDATE, --update UPDATE
                        Updates the corpus by downloading new papers. Requires
                        -k or --limit (If not provided, default will be used)
                        and -q or --query (must be provided) to be given.
                        Takes the path to the json as the input.
  --onlyquery           Saves json file containing the result of the query in
                        storage. The json file can be given to --restart to
                        download the papers later.
  -c, --makecsv         Stores the per-document metadata as csv. Works only
                        with --api method.
  --synonym             Results contain synonyms as well.
