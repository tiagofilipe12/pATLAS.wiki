# Dynamic views

Dynamic views consist of views that are dynamically generated and thus that are 
not static, i.e., the url may vary (e.g. with different hash identifiers or 
with different arguments). These views will make special interactions with the 
pATLAS database in order to return some result in the form of a file or
unique display to the user.

## /api/senddownload/

Methods:
- `GET`
- `POST`

### `GET`

This method allow users to download sequences using just the url. E.g.:
```
http://www.patlas.site/api/senddownload/?accession=<list_of_accessions>
```

This request will use the `SequenceDB` model.

#### Advantages and disadvantages
* This method doesn't require any addition to the database.
* This method is limited because larger `list_of_accessions` may take too long 
or even return no answer from the server. In such cases the `POST` method is preferred.

### `POST`

As described above this method scales the functionality of the `GET` method,
allowing to make large requests of accession numbers to download. However, 
this comes at a cost. This will require to make a `POST` to the `fasta_download`
database table (using the FastaDownload model class) adding a unique hash to 
the accession numbers that will be 
downloaded and instead of triggering the download, this will retrieve as a response
a **URL**, which is unique for each list of accession numbers.

Example retrieved URL:

```
http://www.patlas.site/downloads/?query=<some_hash>
```

Then, visiting this url will trigger the download, using the `/downloads` view 
(described below).

## /downloads/

Methods:
- `GET`

### `GET`

This will query the `fasta_download` table to retrieve a list of accession numbers
associated with the hash provided in the URL argument called `query`.
After retrieving this list of accession numbers the `sequence_db` will be queried
to retrieve the desired sequences to a file. This function uses a generator, which
will yield the file in the response, **not saving anything in the server itself**.

Then the entry is automatically removed from the `fasta_download` table 
after the request is done.

#### Checks

The argument is checked to be a boolean (hash), if it is not an hash then the server
will return `400` error.

## /api/sendmetadata/

Methods:
- `GET`
- `POST`

### `GET`

This method allows to fetch metadata using URLs similarly to what is done in the 
`/api/senddownload/` view. E.g.:

```
http://www.patlas.site/api/sendmetadata/?accession=<list_of_accessions>
```

Here accession is the recognized argument by the request parser. However, as 
previously mentioned the `GET` method is limiting and might not be the easiest
way to use the API to download metadata.

### `POST`

This method extends the `GET` described above. Usage documentation can be found
[here](https://patlas.gitbook.io/docs/api/download_api#download-metadata).

Then, both `GET` and `POST` work in a similar fashion:
1. query `plasmid` table
2. query `card` table
3. query `database` table
4. query `positive` table

This will generate a JSON file with a dictionary in which each query is a 
different key. Here, again, the file is generated on the file and it is not stored
in the machine where the service is running.

## /results/

Methods:
- `GET`
- `POST`

### `GET`

Here this method is a simple redirect to another view and passes `query` 
argument to the `/` view (described below).

E.g.:
```
 http://patlas.site/results?query=<hash>
```

Therefore, this will basically pass the hash has an argument to the `/` view.

### `POST`

This method is what in fact sends the request to the database in order to 
store the results to display for the user. In order to assure that each user gets
a unique url, this hash is done from the json sent. Therefore if for some 
extremely unlikely event two different users send the same json file with results
the hash will be the same, but this will not have any implications since they both
will see exactly the same output in the pATLAS interface. In this case if the 
database entry already exists the application will raise a warning and retrieve
the url to the user anyway.

This request has a couple of checks:
1. Checks if `type` entry in requested json is authorized. This prevents users
to send odd entries within the sent json. There is also another check that checks if
 `type` exists and is a string. If any of these checks fails the app will return an error 
message and `400` error.
2. Check if entry `samples` within the sent json is a dictionary. If it fails it
returns an error message and `400` error.
3. Checks if `samples` entry exists in the sent json. If it fails it returns
an error message and `400` error.
4. Checks if requested json exists and if not raises a `400` error.
5. Checks whether the entry is already in the database and if so raises a
warning in the backend and still retrieves the url to the user, however, avoids 
the duplication of keys within the database.

This method will return to the user a unique URL that will be handled by the 
`GET` method (described above).

## / or /index

Methods:
- `GET`

### `GET`

This method fetches the [index.html](https://github.com/tiagofilipe12/pATLAS/blob/master/patlas/db_manager/db_app/templates/index.html) file,
which is the main html that loads the entire application.

This however has a catch. When this results from a redirect from the `/results/`
route it will have args called `query` this will set a global variable (`requestResults`) within
`index.html` which will then be used by `visualization_functions.js` to load the
page in a different way, allowing users to directly show results in the default or
filtered matrix (depending on what the users chooses to do). Otherwise, if it
is a default access, without any args `requestResults` will not be defined and thus
rendering the default pALTAS matrix.
