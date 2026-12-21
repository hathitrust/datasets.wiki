# Page-level features from 18.7 million volumes

HTRC Extracted Features 2.5 is the most current version of a derived dataset consisting of metadata and data elements extracted from volumes in the HathiTrust Digital Library. The dataset is composed of 18.7 million JSON files representing a snapshot of the HathiTrust corpus from April 2025. 

The EF2.5 dataset expands EF2.0, released in 2020. The data schema is the same as 2.0, but now includes an additional 1.6 million more volumes.

All texts and metadata records were freshly processed to include substantial improvements in OCR quality since 2020. Files are in JSON-LD format, and use semantics from the [Schema.org](http://schema.org/) web ontology with custom extensions.

This documentation describes the structure and data in the HTRC Extracted Features 2.5 files for users of those files. The file structure and data schema for EF2.5 are identical to those for EF2.0. Because EF2.5 is designed to be updated incrementally under the same version number, it is important to include an "accessed on" date in any citations. The specific features extracted are described in more detail below.

You can also refer to technical documentation of the Extracted Features 3.0 JSON-LD schema [here](https://schemas.hathitrust.org/EF_Schema_v_3.0). The schema was developed collaboratively with JSTOR-Portico, and it could be applied to data from non-HathiTrust sources to create compatible datasets. This version of the extracted features vocabulary is designed as a [linked data](https://www.w3.org/DesignIssues/LinkedData.html) standard ([JSON-LD](https://w3c.github.io/json-ld-syntax/)).

## Data Stats

| Metric | Count |
|---|---:|
| # of volumes represented | 18,725,868 |
| # of pages represented | 6,867,699,164 |
| # of tokens represented | 3,255,304,293,468 |
| # files derived from in-copyright volumes | 9,969,251 |
| # pages derived from in-copyright volumes | 3,561,896,776 |
| # tokens derived from in-copyright volumes | 1,656,479,697,589 |
| # files derived from public domain & Creative Commons volumes | 7,816,840 |
| # pages derived from public domain & Creative Commons volumes | 2,953,027,118 |
| # tokens derived from public domain & Creative Commons volumes | 1,424,184,749,081 |

## Downloading the files
See [directions for Extracted Features v.2.5](https://htrc.atlassian.net/wiki/spaces/COM/pages/43288147/Downloading+Extracted+Features#EF2download)

## Citation
John A. Walsh, Boris Capitanu, Ryan Dubnicek, Jacob Jett, Deren Kudeki, Glen Layne-Worthey, Samitha Liyanage, Peter Organisciak, Sandeep Puthanveetil Satheesan, Lianet Sepúlveda Torres, Janet Swatscheno, J. Stephen Downie (2025). The HathiTrust Research Center Extracted Features Dataset (2.5). HathiTrust Research Center. https://doi.org/10.13012/PXP0-F135. Accessed on MM/DD/YYYY.

This feature dataset is released under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).

## Files and file format
1 Extracted Features file per volume

There is one Extracted Features 2.5 file per volume from HathiTrust that has been processed into the dataset. (18.7 million volumes processed = 18.7 million Extracted Features files in the entire dataset.)

The dataset is not continuously updated, and files are not created on request. There are volumes in HathiTrust for which an associated Extracted Features file does not exist.

### Size of the entire dataset

Each Extracted Features file is BZIP2 compressed.

The entire compressed dataset is 4.4TB.

For that reason, we advise against downloading the entire dataset unless you are prepared to store and work with that amount of data. 

### File sections

The main sections are the [metadata block](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-MetadataSection) and the [features block](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-FeaturesSection). For a basic overview, follow [this introductory guide ](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295950)to the HTRC Extracted Features 2.5 format.

### JSON-LD and the linked data format

Extracted Features 2.5 files are in JSON-LD format. The linked data integration is new to this version of HTRC Extracted Features, and incorporates semantics from the [Schema.org](https://schema.org/) web ontology with extensions of our devising. 

Linked data is found primarily in the metadata section of the file, and it connects to ontologies and vocabularies like [Schema.org](http://schema.org/), or to authorities databases such as [Virtual International Authority File (VIAF)](http://viaf.org/) or [Library of Congress linked data resources](https://id.loc.gov/). When no entry was found in a 3rd-party database, a non-authoritative placeholder entity was created for the name in a named entity database maintained by HTRC. 

### Terminology
These terms found in the documentation may be unfamiliar. 

**Volume**: A digitized item in the HathiTrust Digital Library, may be a book, an issue of a periodical, or several items bound together. Represents a physical item that would be pulled off a library shelf and digitized as one object.

**Object**: A key-value pair in the JSON file. Denoted by curly braces. E.g. {type:”Book”}

**Node**: A linked data concept, they are the individual elements that make up a JSON-LD document’s [graph](https://www.w3.org/TR/rdf11-concepts/#dfn-rdf-graph) (the subject-object-predicate of a linked data triple). [Read more.](https://www.w3.org/TR/rdf11-concepts/#dfn-node) They can be:

* A number or string
* Arrays (a list)
* Node objects (0 to more node properties)
* Arrays that list node objects

**Term**: A label for a particular node

## Feature File Documentation

### Repeating terms

Some terms in the Extracted Features files repeat, and their values depend on their context within the file. The repeating terms are described below.

**id**
Description: Used to uniquely identify the nodes composed by the Extracted Features file. Each id is a URI that allows a node to be externally referenced. 

**type**
Description: Part of linked data standards. Wherever possible, we have used types that have already been defined in the [Schema.org](http://schema.org/) vocabulary. In places where this was not possible, we have either defined new types or extended Schema.org types through development of a sub-class. 

**name**
Description: Used wherever [Person](https://schema.org/Person) and [Organization](https://schema.org/Organization) object types are found in the metadata block. It identifies a Person or Organization in a human readable manner.

### File description section

Each Extracted Features file opens with metadata describing the file itself.

#### **@context**
Description: Links to a [context document](https://w3c.github.io/json-ld-syntax/#the-context), created by HTRC, which maps terms in the Extracted Features 2.5 file.

Value: The URL identifying the context document. Always “https://worksets.htrc.illinois.edu/context/ef_context.jsonld” 

####  **schemaVersion**
Description: The version of the extracted features schema.

Value: “3.0”

#### **id**
Description: See [Extracted Features [v.2.5]#id](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-id)

Value: The URL identifying the Extracted Features file. E.g., "https://data.analytics.hathitrust.org/extracted-features/20250321/oksu.36135019278250"

#### **htid**
Description: Every volume in HathiTrust is assigned a unique HathiTrust identifier (htid). 

Value: The HathiTrust volume identifier. E.g. “ufl2.uf00103078_0000”

####  **type**
Description: See [Extracted Features [v.2.5]#type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-type)

Value: “DataFeed” [[Learn more](https://schema.org/DataFeed)]

#### **publisher**
Description: Describes HTRC, the publisher of the Extracted Features files. Consists of three parts: id, type, and name. 

* id
  * Description: See [id](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-id)
    * Value: “https://analytics.hathitrust.org/”

* Type
  * Description: See [type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-type)
    * Value: “Organization”

* Name
  * Description: See [name](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-name)
    * Value: “HathiTrust Research Center”

#### **datePublished**
Description: The date the Extracted Features file was created, in YYYYMMDD format [[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)]

Value: E.g. “20200221”

### Metadata section
Metadata primarily about the volume described by the Extracted Features file. 

The metadata is received from HathiTrust in [MARC](https://www.loc.gov/marc/umb/) (library catalog metadata) format. ([Learn more about HathiTrust metadata](https://www.hathitrust.org/zephir).) It is then transformed to the [Bibframe standard](https://www.loc.gov/bibframe/), which is a linked data standard. By shifting the metadata from MARC to Bibframe, we are able to improve the overall quality of the metadata by providing links to more contemporary authorities sources for metadata (such as [VIAF](https://viaf.org/), etc.). As a final step, the metadata is converted into the Extracted Features metadata section format.

If there would be no value for a field, then it is left out of the file. Therefore, you may not find all of the fields below in a given Extracted Features 2.5 file.

 

metadata
Description: Denotes the start of the metadata part of the Extracted Features file. The metadata describes the volume from HathiTrust represented by the Extracted Features file. 

schemaVersion
Description: The schema version for the metadata block of the Extracted Features file.

Value: A URL linking to the schema. "[https://schemas.hathitrust.org/Extracted Features_Schema_MetadataSubSchema_v_3.0](https://schemas.hathitrust.org/EF_Schema_MetadataSubSchema_v_3.0)"

Type: Single value

id
Description: See [id](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-id)

Value: The Handle URL for the volume, which will point to the volume in the HathiTrust Digital Library. E.g. "http://hdl.handle.net/2027/mdp.39015062779023"

Type: Single Value

type
Description: See [type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-t)

Value: Either “Book”, “PublicationVolume”, or “CreativeWork” depending on the value found in the [Issuance](http://id.loc.gov/ontologies/bibframe.html#c_Issuance) field of the corresponding Bibframe record. When the Bibframe Issuance value is ‘mono’, the [Book](https://schema.org/Book) type is assigned. When the value is ‘serl’, the [PublicationVolume](https://schema.org/PublicationVolume) type is assigned. In all other cases the [CreativeWork](https://schema.org/CreativeWork) type is assigned. The Bibframe Issuance is derived from a variety of fields in the MARC record, including [Control Fields](https://www.loc.gov/marc/bibliographic/bd00x.html) and [Physical Description Fields](https://www.loc.gov/marc/bibliographic/bd3xx.html). Additionally, "[DataFeedItem](https://schema.org/DataFeedItem)" will always be listed as a type to reflect the item's relationship with the Extracted Features file.

Type: Array of values

dateCreated
Description: The date on which the metadata portion of the Extracted Features file is generated, in YYYYMMDD format [[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)]

Value: E.g., “20200209”

Type: Single value

title
Description: The title of the volume when the type (above) is “[Book](https://schema.org/Book)” or “[CreativeWork](https://schema.org/CreativeWork)”.

Value: Derived from the Bibframe [title](http://id.loc.gov/ontologies/bibframe.html#c_Title), which originates from the [Title & Title-Related Fields](https://www.loc.gov/marc/bibliographic/bd20x24x.html) in the MARC record.

Type: Single value

alternateTitle
Description: An alternate title for a bibliographic entity described by the Extracted Features file.

Value: Derived from the Bibframe [title](http://id.loc.gov/ontologies/bibframe.html#c_Title) where the [rdf:type](https://www.w3.org/TR/rdf-schema/#ch_type) is “[VariantTitle](http://id.loc.gov/ontologies/bibframe.html#c_VariantTitle)”. Originates from a variety of fields in the MARC record, including [Main Entry Fields](https://www.loc.gov/marc/bibliographic/bd1xx.html) and [Title & Title-Related Fields](https://www.loc.gov/marc/bibliographic/bd20x24x.html). Additionally, if there are multiple valid values for title, one value will be used and all additional values will be listed as alternateTitles.

Type: Single value or array of values

enumerationChronology
Description: Information regarding which volume, issue, and/or year the HathiTrust volume was published.

Value: Taken from the Bibframe [enumerationAndChronology](http://id.loc.gov/ontologies/bibframe.html#c_EnumerationAndChronology) node, which is derived from a variety of fields in the MARC record, including [Holdings Fields](https://www.loc.gov/marc/bibliographic/bd84188x.html) and [Locally Added Fields](https://www.oclc.org/bibformats/en/9xx.html).

Type: Single value

publisher
Description: Information about the publisher(s) of the volume described by the Extracted Features file. Includes type, name, and id. [[Learn more](https://schema.org/publisher)] 

Type: Single object or array of objects

type
Description: See [type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-type)

Value: Either “[Organization](https://schema.org/Organization)” or “[Person](https://schema.org/Person)”. Taken from the type node for the Bibframe [provisionActivity’s](http://id.loc.gov/ontologies/bibframe.html#c_ProvisionActivity) [agent](http://id.loc.gov/ontologies/bibframe.html#c_Agent). 

Type: Single value

id 


Description: See [id](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-id)

Value: A URL identifying the publisher, such as a Handle URL, ORCID, etc.

Type: Single value

Name
Description: See [name](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-name)

Value: Taken from the label node for the Bibframe [provisionActivity’s](http://id.loc.gov/ontologies/bibframe.html#c_ProvisionActivity) [agent](http://id.loc.gov/ontologies/bibframe.html#c_Agent). Derived from the [Imprint field](https://www.loc.gov/marc/bibliographic/bd260.html) in the MARC record.

Type: Single value

pubPlace
Description: Information about where the volume was first published. Includes id and type.[[Learn more](https://schema.org/location)] 

Type: Single object or array of objects

id 
Description: See [id](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-id)

Value: Taken from the Bibframe [Instance’s](http://id.loc.gov/ontologies/bibframe.html#c_Instance) [provisionActivity’s](http://id.loc.gov/ontologies/bibframe.html#c_ProvisionActivity) [place](http://id.loc.gov/ontologies/bibframe.html#c_Place) [rdf:about](https://www.w3.org/TR/rdf11-primer/) [node](https://www.w3.org/TR/rdf11-concepts/#dfn-node), which are derived from the [country codes](http://standard/) in the MARC 008 field.

Type: Single value

 

type

Description: See [type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-t)

Value: “Place” [[Learn more](https://schema.org/Place)]

Type: Single value


name

Description: See [name](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-name)

Value: Corresponds to information in the [Imprint field](https://www.loc.gov/marc/bibliographic/bd260.html) in the MARC record.

Type: Single value

pubDate 
Description: The year in which that edition of the volume was first published.[[Learn more](https://schema.org/datePublished)] 

Value: Taken from the Bibframe [provisionActivity](http://id.loc.gov/ontologies/bibframe.html#c_ProvisionActivity) [date](http://id.loc.gov/ontologies/bibframe.html#p_date), which is derived from the [Imprint field](https://www.loc.gov/marc/bibliographic/bd260.html) in the MARC record.

Type: Single value

genre 
Description: Information about the volume’s genre, as determined by the cataloger of the work. [[Learn more](https://schema.org/genre)] 

Value: Taken from the Bibframe [Work’s](http://id.loc.gov/ontologies/bibframe.html#c_Work) [genreForm](http://id.loc.gov/ontologies/bibframe.html#p_genreForm) node and corresponds to a controlled vocabulary, e.g., the [MARC Genre Terms List](http://id.loc.gov/vocabulary/marcgt.html). Values are derived from the [Genre/Form Field](https://www.loc.gov/marc/bibliographic/bd655.html) in the MARC record.

Type: Single value or array of values

category 
Description: The volume’s topic or topics. [[Learn more](https://schema.org/about)] 

Value: Derived from the Bibframe [Work’s](http://id.loc.gov/ontologies/bibframe.html#c_Work) [ClassificationLcc](http://id.loc.gov/ontologies/bibframe.html#c_ClassificationLcc) node. Represents the natural language label for the Library of Congress Classification (LCC) value based upon the [Library of Congress’s LCC standard documentation](https://www.loc.gov/aba/publications/FreeLCC/freelcc.html).

Type: Singe value or array of values

language
Description: The cataloger-determined language or languages of the volume.

Value: Taken from the Bibframe [Work’s](http://id.loc.gov/ontologies/bibframe.html#c_Work) [language’s](http://id.loc.gov/ontologies/bibframe.html#p_language) [identifiedBy’s](http://id.loc.gov/ontologies/bibframe.html#p_identifiedBy) value node, which is derived from the [Language Code field](https://www.loc.gov/marc/bibliographic/bd041.html) in the MARC record. 

Type: Single value or array of values

accessRights
Description: The copyright status of the volume. 

Value: Corresponds to attributes in [HathiTrust’s accessRights database](https://www.hathitrust.org/rights_database#DatabaseLayout). Derived from a HathiTrust-local MARC field (974r) that is added to bibliographic records as they are processed at HathiTrust.

Type: Single value

accessProfile
Description: Restrictions derived from source institution.

Value: Mapping from source to document access used in [HathiTrust's access determination logic](https://www.hathitrust.org/access_determination#ProfileMapping). Derived from a HathiTrust-local MARC field (974a) that is added to bibliographic records as they are processed at HathiTrust

Type: Single value

lastRightsUpdateDate
Description: The most recent date the volume's copyright status was updated.

Value: Derived from a HathiTrust-local MARC field (974d) that is added to bibliographic records as they are processed at HathiTrust.

Type: Single value

contributor 
Description: Contains information regarding the author(s), editor(s), or other agents involved in creating the volume. Consists of id, type, and name. [[Learn more](https://schema.org/contributor)] 

Type: Single object or array of objects

id 


Description: See [id](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-id)

Value: A URL taken from the Bibframe [agent](http://id.loc.gov/ontologies/bibframe.html#c_Agent) that links to an authorities database (e.g., [VIAF](https://viaf.org/)). 

Type: Single value

type
Description: See [type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-typ)

Value: Either the [Person](https://schema.org/Person) or [Organization](https://schema.org/Organization). Taken from the Bibframe [agent](http://id.loc.gov/ontologies/bibframe.html#c_Agent) [type](https://w3c.github.io/json-ld-syntax/#specifying-the-type). 

Type: Single value

name
Description: The name of the person or organization who created the volume. See also [name](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-name)

Value: Taken from the Bibframe [agent’s](http://id.loc.gov/ontologies/bibframe.html#c_Agent) label. Derived from a variety of fields in the MARC record, including [Main Entry Fields](https://www.loc.gov/marc/bibliographic/bd1xx.html), [Title and Title-Related Fields](http://www.loc.gov/marc/bibliographic/bd20x24x.html), and [Added Entry Fields](https://www.loc.gov/marc/bibliographic/bd70x75x.html).

Type: Single value

typeOfResource
Description: The cataloger-determined resource type of the volume (e.g., text, image, etc.).

Value: The data value of this node is taken from the Bibframe [Work’s](http://id.loc.gov/ontologies/bibframe.html#c_Work) [type](https://w3c.github.io/json-ld-syntax/#specifying-the-type) node, which is derived from the MARC record’s 008 [Fixed-Length Data Elements Field](https://www.loc.gov/marc/bibliographic/bd008.html).

Type: Single value

sourceInstitution
Description: Contains information about the institution that contributed the volume to [HathiTrust](https://www.hathitrust.org/). Always has a type [node](https://www.w3.org/TR/rdf11-concepts/#dfn-node) and a name [node](https://www.w3.org/TR/rdf11-concepts/#dfn-node). [[Learn more](https://schema.org/provider)]

Type: Single object

type
Description: See [type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-type)

Value: Always “[Organization](https://schema.org/Organization)”

Type: Single value

name
Description: The name of the source institution. See also [name](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-name)

Value: Derived from a HathiTrust-local MARC field (974c) that is added to bibliographic records as they are processed at HathiTrust.

Type: Single value

mainEntityOfPage
Description: An array of URLs linking to various metadata records describing the volume represented by the Extracted Features file. [[Learn more](https://schema.org/mainEntityOfPage)]

Value: The array typically contains 3 URLs that point to the [HathiTrust Bibliographic API](https://www.hathitrust.org/bib_api): HathiTrust brief bibliographic record, HathiTrust full bibliographic record, and the HathiTrust catalog record.

Type: Array of values

oclc
Description: The OCLC number for the volume. An OCLC number is an identifier assigned to items as they are cataloged in a library. 

Value: Derived from the MARC record’s [System Control Number field](https://www.oclc.org/bibformats/en/0xx/035.html) (035).

Type: Single value or array of values

lcc
Description: The Library of Congress Classification number for the volume. An LCC number is a type of call number that would be used to locate an item on a library shelf. 

Value: Derived from the MARC record’s [LC Classification Number field](https://www.loc.gov/marc/authority/ad053.html) (053). E.g. PG7158.M76 E23

Type: Single value or array of values

lccn
Description: The Library of Congress Control Number for the volume. An LCCN is a unique number that is assigned during cataloging.

Value: Derived from the MARC record’s [Library of Congress Control Number field](https://www.loc.gov/marc/authority/ad010.html) (010). 

Type: Single value or array of values

issn
Description: The ISSN of the volume (when a journal). [[Learn more](https://schema.org/issn)]

Value: Taken from the Bibframe [Instance’s](http://id.loc.gov/ontologies/bibframe.html#c_Instance) [identifiedBy’s](http://id.loc.gov/ontologies/bibframe.html#p_identifiedBy) [Issn](http://id.loc.gov/ontologies/bibframe.html#c_Issn) node, which is derived from the MARC record’s [ISSN field](https://www.loc.gov/marc/authority/ad022.html). 

Type: Singe value or array of values

isbn
Description: The ISBN of the volume (when a book). [[Learn more](https://schema.org/isbn)]

Value: Taken from the Bibframe [Instance’s](http://id.loc.gov/ontologies/bibframe.html#c_Instance) [identifiedBy’s](http://id.loc.gov/ontologies/bibframe.html#p_identifiedBy) [Isbn](http://id.loc.gov/ontologies/bibframe.html#c_Isbn) node, which is derived from the MARC record’s [ISBN field](https://www.loc.gov/marc/authority/ad020.html).

Type: Single value or array of values

isPartOf
Description: Contains information on the larger work that the a serial volume is a part of. [[Learn more](https://schema.org/isPartOf)]

Type: Single object

id
Description: See [id](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-i)

Value: A WorldCat URL identifying the overarching work.

Type: Single value

type
Description: See [type](https://htrc.atlassian.net/wiki/spaces/COM/pages/43295914/Extracted+Features+v.2.0#ExtractedFeatures[v.2.0]-type)

Value: Always "[CreativeWorkSeries](https://schema.org/CreativeWorkSeries)"

Type: Single value

journalTitle
Description: The title of the parent work. See also 

Value: Take from the Bibframe [Work's](https://id.loc.gov/ontologies/bibframe.html#c_Work) [Title](https://id.loc.gov/ontologies/bibframe.html#c_Title) node, which is derived from a variety of fields in the MARC record, including [Main Entry Fields](https://www.loc.gov/marc/bibliographic/bd1xx.html) and [Title and Title-Related Fields](https://www.loc.gov/marc/bibliographic/bd20x24x.html).

Type: Single value


### Features section
This portion of the Extracted Features file contains all of the unigram tokens (i.e. words), token counts, and other calculated or algorithmically-derived data from the HathiTrust volume. 

The full text of the volume is tokenized using [Stanford NLP](https://stanfordnlp.github.io/stanfordnlp/models.html), which includes part-of-speech detection. The tokens are tagged with part-of-speech tags using the [tagsets from Stanford NLP](https://nlp.stanford.edu/software/pos-tagger-faq.html#tagset).

After an initial section containing volume- and EF file-level metadata, this section is divided into JSON arrays for each page in the volume. Nested within those page-level arrays are arrays for the header, body, and footer of the page. 

Fields that would be empty (i.e. if the algorithm does not detect content on a page) are given NULL values.

features
Description: Denotes the start of the features part of the Extracted Features file. 

id
Description: See [id](https://docs.google.com/document/d/1VtGAmkfBzkOrc80272l_VyDzUjzOYhdxgILsnpz2Yfs/edit?ts=5e8738bc#bookmark=id.4grmp3vnd4qb)

Value: The Handle URL identifying the HathiTrust volume

type
Description: See [type](https://docs.google.com/document/d/1VtGAmkfBzkOrc80272l_VyDzUjzOYhdxgILsnpz2Yfs/edit?ts=5e8738bc#bookmark=id.t2nh04b45snv)

Value: “DataFeedItem”

schemaVersion
Description: The version of the features part of the Extracted Features document model.

Value: A URL linking to the schema. "[https://schemas.hathitru…_FeaturesSubSchema_v_3.0](https://schemas.hathitrust.org/EF_Schema_FeaturesSubSchema_v_3.0)"

dateCreated
Description: The date the data features were generated in in YYYYMMDD format. [[ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)] Note that this will be different from the dateCreated for both the metadata block and the overall Extracted Features file.

Value: E.g. “20200209”

pageCount 
Description: The number of page scans in the volume, which is equivalent to the number of scanned images making up the digital object in the HathiTrust Digital Library.

Value: A number corresponding to the number of pages.

pages
Description: An array of individual page objects (one per page of the volume).

seq 
Description: The sequence number of the page in the volume. Corresponds to the digital object, so that the first scan in the volume is “00000001”, which may be the cover, a title page, or something else.

Value: E.g. “"00000001" or “00000055”

version 
Description: A hash of the page content used to compute the features for the page. Volumes in HathiTrust may be updated to improve scan or OCR quality or correct an issue, which would cause the text data to change, and, if features are reprocessed, a new hash would result.

Value: The alphanumeric hash. 

calculatedLanguage
Description: The most probable language of the text on the page. [Determined algorithmically, and specified by language codes](https://github.com/optimaize/language-detector).

Value: A code for the language. Will be null if no language detected, or if the language was not recognized by the algorithm. 

tokenCount
Description: The total number of tokens detected on the page. 

Value: A number representing the number of tokens.

lineCount
Description: The total number of lines of text detected on the page.

Value: A number representing the lines. 

emptyLineCount
Description: The total number of empty lines on the page.

Value: A number representing the empty lines. 

sentenceCount
Description: The total number of sentences detected on the page.

Value: A number representing the sentences.

header
Description: The header portion of the page.

tokenCount
Description: The total number of tokens detected in the header of the page.

Value: A number representing the tokens.

lineCount
Description: The total number of lines detected in the header of the page.

Value: A number representing the lines.

emptyLineCount
Description: The total number of empty lines detected in the header of the page.

Value: A number representing the empty lines.

sentenceCount
Description: The total number of sentences detected in the header of the page.

Value: A number representing the sentence count.

beginCharCount
Description: An array of the first non-White Space characters detected on lines in the header and their occurrance counts.

Value: The character and the number of times it occurs. E.g. “R:1”

endCharCount
Description: An array of the last non-White Space characters on detected lines in the header and their occurrance counts.

Value: The character (letter, number, or punctuation) and the number of times it occurs. E.g. “g:5”

tokenPosCount
Description: An array of individual tokens with their corresponding part of speech and occurrence counts in the header of the page. If the language is one that is recognized by the [Stanford NLP](https://nlp.stanford.edu/software/pos-tagger-faq.html#tagset) parser ("ar", "zh", "en", "fr", "de", "es") StanfordNLP models for the language are used to tokenize the text and do part-of-speech tagging. Otherwise, a whitespace tokenizer is used. 

Value: The token, its part of speech (represented by the [Penn Tree Bank](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) for English), and a number representing the number of times that token appeared in the header. 

body
Description: The body portion of the page.

tokenCount
Description: The total number of tokens detected in the body of the page.

Value: A number representing the tokens.

lineCount
Description: The total number of lines detected in the body of the page.

Value: A number representing the lines.

emptyLineCount
Description: The total number of empty lines detected in the body of the page.

Value: A number representing the empty lines.

sentenceCount
Description: The total number of sentences detected in the body of the page.

Value: A number representing the sentence count.

beginCharCount
Description: An array of the first non-White Space characters detected on lines in the body and their occurrence counts.

Value: The character and the number of times it occurs. E.g. “R:1”

endCharCount
Description: An array of the last non-White Space characters detected on lines in the body and their occurrence counts.

Value: The character (letter, number, or punctuation) and the number of times it occurs. E.g. “g:5”

tokenPosCount
Description: An array of individual tokens with their corresponding part of speech and occurrence counts in the body of the page. If the language is one that is recognized by the [Stanford NLP](https://nlp.stanford.edu/software/pos-tagger-faq.html#tagset) parser ("ar", "zh", "en", "fr", "de", "es") StanfordNLP models for the language are used to tokenize the text and do part-of-speech tagging. Otherwise, a whitespace tokenizer is used. 

Value: The token, its part of speech (represented by the [Penn Tree Bank](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) for English), and a number representing the number of times that token appeared in the header.

capAlphaSeq
Description: The longest length of the alphabetical sequence of capital characters starting a line.

Value: A number representing the length. 

footer
Description: The footer portion of the page.

tokenCount
Description: The total number of tokens detected in the footer of the page.

Value: A number representing the tokens.

lineCount
Description: The total number of lines detected in the footer of the page.

Value: A number representing the lines.

emptyLineCount
Description: The total number of empty lines detected in the footer of the page.

Value: A number representing the empty lines.

sentenceCount
Description: The total number of sentences detected in the footer of the page.

Value: A number representing the sentence count.

beginCharCount
Description: An array of the first non-White Space characters detected on lines in the footer and their occurrence counts.

Value: The character and the number of times it occurs. E.g. “R:1”

endCharCount
Description: An array of the last non-White Space characters on detected lines in the footer and their occurrence counts.

Value: The character (letter, number, or punctuation) and the number of times it occurs. E.g. “g:5”

tokenPosCount
Description: An array of individual tokens with their corresponding part of speech and occurrence counts in the footer of the page. If the language is one that is recognized by the [Stanford NLP](https://nlp.stanford.edu/software/pos-tagger-faq.html#tagset) parser ("ar", "zh", "en", "fr", "de", "es") StanfordNLP models for the language are used to tokenize the text and do part-of-speech tagging. Otherwise, a whitespace tokenizer is used. 

Value: The token, its part of speech (represented by the [Penn Tree Bank](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) for English), and a number representing the number of times that token appeared in the header.