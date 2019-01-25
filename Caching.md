In the interest of performance, a structured caching approach will be taken. At the file level, we have a cache folder:
```
cache
|
|---- files
|     |-----q-john-ate-the-cat.txt
|     |-----q-blah-blah-blah.txt
|
|-----binary
      |-----conceptnet.nmp
```
So we have binary files representing data structures and we have a list of files representing each question. This mightn't scale well to thousands of questions, but should be fine in the meantime where n=5 - n= 20 questions will be tested.
Additionally, any extra data structures can be cached inside of the binary files. 

It seems likely that we will use a JDBC connection and perhaps choose to build the initial solution on Redshift or MariaDB for the initial question answering, but may move to an import to SQLite soon after. It should be noted that at this stage, the user experience of a hypothetical application cannot be prioritized over the science, performance or other measures, so long as the experience of the other researchers is considered. 

