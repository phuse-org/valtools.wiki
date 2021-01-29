Exported {valtools} functions follow a prefix naming convention to group functions by activity and facilitate auto-complete, as recommended in the [ROpenSci Packaging guide](https://devguide.ropensci.org/building.html#package-api)

- `vt_scrape_`: scrape from .Rmd/.md files into R data objects for including in summary tables, e.g. NEWS, coverage matrices 
- `vt_kable_`: convert R data objects into `kableExtra` or `knitr_kable` code suitable for dropping into an RMD chunk `asis`
- `vt_doc_`: generate specification and test case coverage files for use with `vt_scrape_`
- `vt_shiny_`: call a shiny app for interactive user acceptance testing 
- `vt_run_`: run code for side effects e.g. execute test code.