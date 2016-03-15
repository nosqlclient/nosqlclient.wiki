## 4. User Manual
After you've connected a specified database server. You can simply manage your collections by navigation panel.

## 4.1. Query Execution
Every query has a different template, and whenever you select one the template will be dynamically rendered.
![Query selection](http://mongoclient.com/img/manual/1.png)

And every selector has autocompletion if you enable it from the **Settings**. 
![2](http://mongoclient.com/img/manual/2.png)

Unfortunately, currently you need to provide a valid **JSON** to query your documents at the selectors of all queries (if exist). You can use string to query **ISODate** and **ObjectIDs**. Current date format information is held under selectors. Soon, querying documents for the date and other mongodb objects, will be much easier, but currently that's the only way. 

Last 20 queries for every collection on each connection is reachable by the **history button** that's placed at the right upper corner. Also you can choose to see results in aceeditor or jsoneditor by **switch result view button** that's placed near the history button. 

![3](http://mongoclient.com/img/manual/3.png) (This's how they look like)

Almost every query template has options, such as **projection, max, limit** etc.
![4](http://mongoclient.com/img/manual/4.png)

Every execution will be placed as a tab result view, therefore you won't lose any of your result view, unless you close the tab. 

## 4.2. Settings
Settings help you to manage some of things such as timeouts, default result view...

* **Max allowed fetch size for FIND query**: If you're not using the **projection** option, this setting can help you prevent fetching too much size documents at once. You can limit fetched document size as MB with this option, don't forget this calculates an average size.

* **Socket timeout**: This option sets the socket timeout for every query.

* **Connection timeout**: This option sets the connection timeout for every query. (For timeout difference you can check this [stackoverflow answer](http://stackoverflow.com/questions/7360520/connectiontimeout-versus-sockettimeout#answer-7360916))

* **Size information in**: You can select a size unit to see every information in. 

* **Default result view**: Default result view for every query execution. (Ace or json editor).

* **Autocomplete feature for selectors**: Enable for autocompletion. (Don't use it for querying huge collections.)

* **Show database statistics**: This option enables **Database Stats** page.

* **Local dump path**: While taking a dump from the **Dump/Restore** page, it will be saved as a file under this directory. 