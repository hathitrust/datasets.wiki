# Page-level features from 18.7 million volumes

HTRC Extracted Features 2.5 is the most current version of a derived dataset consisting of metadata and data elements extracted from volumes in the HathiTrust Digital Library. The dataset is composed of 18.7 million JSON files representing a snapshot of the HathiTrust corpus from April 2025. 

The EF2.5 dataset expands EF2.0, released in 2020. The data schema is the same as 2.0, but now includes an additional 1.6 million more volumes.

All texts and metadata records were freshly processed to include substantial improvements in OCR quality since 2020. Files are in JSON-LD format, and use semantics from the [Schema.org](http://schema.org/) web ontology with custom extensions.

This documentation describes the structure and data in the HTRC Extracted Features 2.5 files for users of those files. The file structure and data schema for EF2.5 are identical to those for EF2.0. Because EF2.5 is designed to be updated incrementally under the same version number, it is important to include an "accessed on" date in any citations. The specific features extracted are described in more detail below.

You can also refer to technical documentation of the Extracted Features 3.0 JSON-LD schema [here](https://schemas.hathitrust.org/EF_Schema_v_3.0). The schema was developed collaboratively with JSTOR-Portico, and it could be applied to data from non-HathiTrust sources to create compatible datasets. This version of the extracted features vocabulary is designed as a [linked data](https://www.w3.org/DesignIssues/LinkedData.html) standard ([JSON-LD](https://w3c.github.io/json-ld-syntax/)).  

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