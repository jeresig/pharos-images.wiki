The artwork metadata should be formatted as a single `.json` file containing an array of objects, one for each artwork record. I recommend using a tool like [JSONLint](http://jsonlint.com/) to verify that the format of the JSON file is correct.

## Sample Data

Full sample metadata for individual artwork records from the Frick, Zeri, and NGA can be found here:
<https://gist.github.com/jeresig/732f1d95f28be95e51d7>

## Fields

##### `id` (String, **Required**)
An ID representing the artwork. Should be unique amongst other records and should be consistent over time (if you were to import additional data later the ID should be the same).

Example: Frick: `"b11104624"`, NGA: `"169424"`

##### `url` (String, **Required**)

A URL pointing to the artwork record on the source's web site.

Example: [Frick](http://arcade.nyarc.org/record=b1110462~S7), [Zeri](http://catalogo.fondazionezeri.unibo.it/scheda.jsp?decorator=layout_S2&apply=true&tipo_scheda=OA&id=27053), [NGA](http://library.nga.gov/imagecollections/mercury/holdingsInfo?bibId=169424)

##### `lang` (String, **Required**)

A two-character country code indicating the language in which the record data is written.

Example: Frick and NGA: `"en"`, Zeri: `"it"`

##### `images` (Array of Strings, **Required**)

A list of file names representing the images associated with the artwork. These names should match the names of the images that were previously uploaded to the service.

Example:

* Frick: `["11477.jpg","11477a.jpg","11477b.jpg"]`
* Zeri: `["70509.jpg","72068.jpg"]`
* NGA: `["dli_1006600136_cor.jpg"]`

##### `title` (String, Recommended)

The title, name, or short description of the artwork. This field is optional but highly recommended as it'll make it easier to browse the artworks.

Example:

* Frick: `"S. John the Baptist Enthroned and Twelve Scenes from His Life."`
* Zeri: `"San Francesco d'Assisi riceve le stimmate"`
* NGA: `"Bacchus"`

##### `objectType` (String, Recommended)

The type of object the artwork is. This field is optional but highly recommended as it'll make it easier to browse the artworks. Must be one of a specific set of values. If your artwork does not conform to one of the following values please [contact me](jeresig@gmail.com) and I'll add it.

Possible Values: `"decorative arts"`, `"drawing"`, `"fresco"`, `"medal"`, `"miniature"`, `"mosaic"`, `"painting"`, `"photo"`, `"print"`, `"sculpture"`, `"stained glass"`

##### `dates` (Array of Objects or Strings, Recommended)

A list of date ranges associated with the artwork (years of its creation, modification, restoration, etc.). It is recommended that you provide dates for the artwork as it will make it much easier to search.

Dates in PHAROS Images represent a range of years associated with an artwork. Dates can be two possible values: Either an object representing the year range or a string describing the year range.

The string representation can be extremely flexible as it uses the [following utility](https://github.com/jeresig/node-yearrange) for parsing dates (turning a string like `"ca. 1540s"` into an object representing the years 1540 - 1549).

If you have fine-grained control over the years representing your dates then you can provide an object with a number of properties which describe the year range:

* `start` (Number): The year which beings the range of years.
* `end` (Number): The year which ends the range of years.
* `circa` (Boolean): Set to `true` if the year range should be taken as an approximation.
* `label` (String): A label to attach to the years (e.g. `"artist's lifetime"`).

Example:

* Frick: `[{"start": 1200,"end": 1299}]`
* Zeri: `[{"label": "sec. XVI","start": 1500,"end": 1528}]`
* NGA: `["published 1832"]`

##### `artists` (Array of Objects, Recommended)

A list of artists associated with the creation of the artwork. It is recommended that you provide an artist with an artwork (even if it's "Anonymous" or "Unknown") as it can help to make the search more useful. The value should be an array of objects with the following fields:

* `name` (String, Required): The name of the artist.
* `pseudonym` (String, Optional): Another name that the artist is known by.
* `dates` (Array of Objects or Strings, Optional): A list of date ranges associated with the artist. See the `dates` property for more information on how this field is formatted.

Example:

* Frick: `[{"name": "Anonymous, Italian School, Sienese, active 13th century."}]`
* Zeri: `[{"name": "Giovanni di Pietro","pseudonym": "Spagna"}]`
* NGA: `[{"name": "Leonardo","dates": "1452-1519"}]`

##### `dimensions` (Array of Objects or Strings)

A list of dimensions representing the artwork. These could measure the outer dimensions of the work with, or without, the frame. They could even provide measurements for the image inside of a print. Like the `dates` field this field can be either an object or a string, the format of which is as follows:

If you have a string representation of the dimensions of the artwork, in which the height then width are specified (in that order), for example: `"40 x 30cm"` or `"60in by 80in"`. All conversions are done with the following [utility library](https://github.com/jeresig/node-parse-dimensions).

If you have exact knowledge of the dimensions then you can provide them as an object with a few fields:

* `unit` (String): The unit in which the dimensions are represented. Possible values into meters (`"m"`), centimeters (`"cm"`), millimeters (`"mm"`), feet (`"ft"`), and inches (`"in"`).
* `width` (Number): The width of the object.
* `height` (Number): The height of the object.
* `depth` (Number): The depth of the object.
* `label` (String): A label for the dimensions (e.g. "includes frame").

Example:

* Frick: `["34 1/4 x 65 in. (including frame)."]`
* Zeri: `["231cm x 403cm"]`
* NGA: `["image: 45 x 29.5 cm; trimmed sheet: 53.9 x 34 cm; sheet: 54 x 35.5 cm"]`

##### `locations` (Array of Objects)

A list of locations in which the artwork is located. Could be the location where the artwork is currently housed or where the photo of the artwork lives. The location object has the following properties:

* `name` (String): The name of the location.
* `country` (String): The country associated with the location.
* `city` (String): The city associated with the location.

Example:

* Frick: `[{"name": "Pinacoteca nazionale di Siena","city": "Siena"}]`
* Zeri: `[{"name": "Galleria Nazionale dell'Umbria","country": "Italia","city": "Perugia"}]`
* NGA: `[{"name": "National Gallery of Art (U.S.)"}]`

##### `categories` (Array of Strings)

A list of categories, or tags, describing the artwork.

Example:
* Frick: `["New Testament."]`
* NGA: `["Fur","Grapes","Deer","Mountains","Trees","Flowers","Clouds","Oceans"]`

##### `medium` (String)

The medium is a free-form field which describes the medium in which the artwork was produced. This could be anything (e.g. "watercolor") and is provided purely as an extra piece of metadata to the user.