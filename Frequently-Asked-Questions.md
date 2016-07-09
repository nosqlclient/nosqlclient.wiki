## 6. Frequently Asked Questions

1. [How to select only specific fields for find/findOne queries ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#1-how-to-select-only-specific-fields-for-findfindone-queries-)
2. [How Mongoclient interprets ObjectIDs and ISODates ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#2-how-mongoclient-interprets-objectids-and-isodates-)
3. [How to prevent Mongoclient's conversion for ObjectIDs and ISODates ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#3-how-to-prevent-mongoclients-conversion-for-objectids-and-isodates-)
4. [Can I manage admin database instead of connected database for admin queries ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#4-can-i-manage-admin-database-instead-of-connected-database-for-admin-queries-)
5. [Can I manage admin database users instead of connected database's ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#5-can-i-manage-admin-database-users-instead-of-connected-databases-)
6. [How can I see my past queries ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#6-how-can-i-see-my-past-queries-) 
7. [Does Mongoclient apply connection pooling strategy ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#7-does-mongoclient-apply-connection-pooling-strategy-)
8. [How do I use autocompletion ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#8-how-do-i-use-autocompletion-)
9. [It keeps throwing not valid json syntax error, what's wrong ?](https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#9-it-keeps-throwing-not-valid-json-syntax-error-whats-wrong-)
10. [Selector ???]
(https://github.com/rsercano/mongoclient/wiki/Frequently-Asked-Questions/#10-selector-)

### 1. How to select only specific fields for find/findOne queries ?
**Projection** (selecting specific fields) is an option for `find` and `findOne` queries. If you choose `find/findOne` query, you'll see a section named as `options` which includes `project` option. After selecting `project` you'll be able to set your projection JSON to a new field.`{"myField":0,"myOtherField":1}`

### 2. How Mongoclient interprets ObjectIDs and ISODates ?
Mongoclient simply converts mongodb specific fields (`ObjectID` and `ISODate`) into strings after a successful query execution, and uses same strategy while using a valid `ObjectID` or `ISODate` on query to convert them into mongodb specific fields. So, you can simply use strings to query these fields.

### 3. How to prevent Mongoclient's conversion for ObjectIDs and ISODates ?
You can simply uncheck the checkboxes placed at the right upper corner of queries. There are two checkboxes, one of them lets you to manage conversion of `ObjectID` and the other one for `ISODate`.

### 4. Can I manage admin database instead of connected database for admin queries ?
Yes, it's simple as checking/unchecking a checkbox that's placed at right upper corner for admin queries. `Checked = Execute on admin`

### 5. Can I manage admin database users instead of connected database's ?
Yes, same way as 4. 

### 6. How can I see my past queries ?
Every query (find/update etc) has history for every collection. This can be reached by right upper corner history button. (Only 20 past queries are being held) Buttons look like: ![3](http://mongoclient.com/img/manual/3.png)

### 7. Does Mongoclient apply connection pooling strategy ?
Yes, for more info you can have a look at [here](https://mongodb.github.io/node-mongodb-native/driver-articles/mongoclient.html#mongoclient-connection-pooling) (NodeJS driver explanation of connection pooling)

### 8. How do I use autocompletion ?
First of all, make sure you've enabled the autocompletion feature from settings page. Afterwards, you can use autocompletion on `selectors` by `CTRL+SPACE` buttons combination. 

### 9. It keeps throwing not valid json syntax error, what's wrong ?
The best shot of solution is putting whole your json into a jsonlint validator (there are a lot in the web) and check what's wrong with it. But probably you don't provide double quotes around your json keys and values.

### 10. Selector ???
Selectors are just simple query sentences with a full valid JSON syntax. For example:

`{"myField":"myFieldValue","myOtherField":{"$regex":"myRegexValue"}}`