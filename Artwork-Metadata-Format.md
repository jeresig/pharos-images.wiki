The artwork metadata should be formatted as a single `.json` file containing an array of objects, one for each artwork record.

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

A list of file names representing the images associated with the artwork.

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

A list of date ranges associated with the artwork (years of its creation, modification, restoration, etc.). It is recommended that you provide dates for the artwork as it will make it much easier to search. See the section on [Dates](#Dates) below for more information on the format of this field.

Example:

* Frick: `{"start": 1200,"end": 1299}`
* Zeri: `{"label": "sec. XVI","start": 1500,"end": 1528}`
* NGA: `"published 1832"`

##### `categories` (Array of Strings)

A list of categories, or tags, describing the artwork.

Example:
* Frick: `["New Testament."]`
* NGA: `["Fur","Grapes","Deer","Mountains","Trees","Flowers","Clouds","Oceans","Cities"]`

## Dates

## Dimensions