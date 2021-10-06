A primary source is a single source of language data (text or speech), such as a newspaper, radio, website, book collection, etc. We're particularly interested in this kind of data as it helps us towards our goal of building a more representative data catalogue by expanding our search beyond online resources that are typically found in NLP datasets. 

You will be asked to fill in information about the availability of the source, its properties including availability and presence of personal information, its owners or producers, and the format of the language data.

# Entry Category, Name, ID, Homepage, Description

First, provide a descriptive name for the resource. This should be a human-readable name such as *Le Monde newspaper*. 

In the next box provide a short `snake_case` unique identifier for the resource, for example `le_monde_primary`. The box will autopopulate based on your name for the resource, but may need modifications if the identifier has already been submitted for another resource.

If available, provide a link to the home page for the resource, e.g. https://www.lemonde.fr/.

Provide a short description of the resource, in a few words to a few sentences. The description will be used to index and navigate the catalogue. 

# Entry Languages and Locations

For each entry, we need to catalogue which languages are represented or focused on, as characterized by both the language names and the geographical distribution of the language data creators who contribute to the primary source. We use language data creators to refer to those who wrote the text or spoke the speech that we refer to as data, as opposed to those who may have found, formatted, or created metadata and annotations for the data.

## Languages

Please add all of the languages that are covered by the resource. You may select the language from the dropdown menu or type out the name of the language and submit by hitting enter. This is the higher-level classification of the languages that currently have working groups in the BigScience project. Selecting the Indic and Niger-Congo languages will open a new selection box for the specific language, and selecting Arabic will open a new selection box for the dialect. An additional textbox is available to provide further comments about the language variety. 

You may also click the `Show other languages` button to add languages that are currently not in the BigScience list. Again, you may select the language from the dropdown menu or type out the name of the language and submit by hitting enter.

Continuing with the above example of *Le Monde newspaper*, you would select `French` for the language and could additionally add a comment that the language variety is that spoken in France, as opposed to Canada or Senegal. 

## Locations

In addition to the names of the languages covered by the entry, we need to know where the language creators are primarily located. You may select full *macroscopic areas* such as continents and/or *specific countries/regions*. Please choose all that apply by selecting from the dropdown menus. 

For *Le Monde newspaper*, the macroscopic area would be `Western Europe` and the specific country would be `France`.

# Entry Representative, Owner, or Custodian

In order to make use of the language data indexed in this entry, we need information about the person or organization that either owns or manages it (data custodian). We may contact them after the hackathon for permission to use their data or for further information when cataloging the data. 

If the data is owned or managed by an organization that has already been submitted to the catalogue, select the data custodian from the dropdown menu and continue with the rest of the form. 

Otherwise, please enter the name of the data custodian in the textbox. From the dropdown box, please select the type of entity you are providing information about. Possible answers include `a private individual`, `a commercial entity`, `a library, museum, or archival institute`, `a university or research institution`, `a nonprofit/NGO`, `a government organization`, and `other`. If you select `other`, please provide a description. 

Select the country, nation, region, or territory where the entity is located or hosted. Please enter the name of a contact person for the entity. The textbox will autopopulate with the name of the entity, but please replace this with the name of an individual if there is a specific person we can direct our query to. If available, please enter an email address that can be used to ask them about using/obtaining their data.

Please select whether you would be willing to contact the entity to ask them about using their data (with support from the BigScience Data Sourcing team). Is yes, please me make sure that your email information is entered in the left sidebar.

If there is a URL where we can find out more information about the data owner/custodian, please add it to the final textbox. For example, please provide the URL of the webpage with their contact information, the homepage of the organization, or even their Wikipedia page if it exists.

For *Le Monde newspaper*, the type is `a commercial entity`, the location of the entity is `France`, the contact name is `Sacha Morard`, the contact email is `droitsdauteur@lemonde.fr` and additional information on the entity is available at `https://fr.wikipedia.org/wiki/Groupe_Le_Monde`. 

# Availability of the Resource: Procuring, Licenses, PII

## Obtaining the data: Online availability and data owner/custodian

Please characterize the availability of the resource with one of four possible answers:
1. Yes - it has a direct download link or links
2. Yes - after signing a user agreement
3. No - but the current owners/custodians have contact information for data queries
4. No - we would need to spontaneously reach out to the current owners/custodians

If yes,then provide the URL where the data can be downloaded. If the data source is a website or collection of files, please provide the top-level URL or location of the file directory. If no, then please provide the email of the person to contact to obtain the data if it is different from the contact email entered for the data custodian in the **Entry Representative, Owner, or Custodian** section.

For *Le Monde newspaper*, the availability answer is `No - we would need to spontaneously reach out to the current ownders/custodians`. The contact was provided in the previous section. 

## Data licenses and Terms of Service

Please provide as much information as you can find about the data's licensing and terms of use. This information will help us determine whether or not we can use the data in the BigScience dataset, for training the BigScience model, and whether or not we can share the data afterwards. Please respond as to whether or not the language data in the resource come with explicit licenses of terms of use.

If yes, select the option that best characterizes the licensing status of the data: `public domain`, `multiple licenses`, `copyright - all rights reserved`, `open license`, `research use`, `non-commercial use`, or `do not distribute`. Select each of the licenses (if more than one) that the data is shared under. If you select `other`, please copy the text for the license or terms of use into the form. The text may be included in a link to the license webpage. You do not neet to copy the text if it corresponds to one of the established licenses that may be selected.

If there are no licenses or terms of service, or if it is unclear as to what they are, please provide your best assessment of whether the data can be used to train models while respecting the rights and wishes of the data creators and custodians. This field will serve as a starting point for further investigation.

*Le Monde newspaper* does come with explicit licenses of terms of use, so select `copyright - all rights reserved`. The license is `other`, copy the text from https://moncompte.lemonde.fr/cgv#ancre_propriete into the textbox. 

## Personally Identifiable Information

Please provide as much information as you can find about the data's contents related to personally identifiable information (PII). This kind of information will impact the BigScience dataset and model in terms of privacy, security, and social impact. For more information please see the BigScience documentation on [Tools to Address PII, Content Rights and Bias](https://docs.google.com/document/d/12jNSbiZDoAUWtXg6fgs0hkUBEEdkHZy7bNVk6oz6MSc/edit#heading=h.k2tpgjjy1cg6). 

We categorize personally identifiable information into three categories:

1. General
- Personally identifying general information includes names, physical and email addresses, website accounts with names or handles, dates (birth, death, etc.), full-face photographs and comparable images, URLS, and biometric identifiers (fingerprints, voice, etc.). 

2. Numbers
- Personally identifying numbers include information such as telephone numbers, fax numbers, vehicle and device identifiers and serial numbers, social security numbers and equivalent, IP addresses, medical record numbers, health plan beneficiary numbers, account numbers, certificate/license numbers, and any other uniquely identifying numbers.

3. Sensitive
- Sensitive information includes descriptions of racial or ethnic origin, political opinions, religious or philosophical beliefs, trade-union membership, genetic data, health-related data, and data concerning a person's sex life or sexual orientation.

Please select whether the resource contains any of these kinds of PII or sensitive information: `yes`, `yes - text author name only`, `no`, or `unclear`. Please note that the default answer should be to assume that there is some kind of PII in the data.

If yes, please select how likely you believe it to be that the resource contains each kind of PII or sensitive information from the dropdown boxes: `very likely`, `somewhat likely`, `unlikely`, or `none`. Then select what kinds of data the resource is likely to contain from the lists of examples in (1), (2), and (3). 

If no or unclear, please select your reason for why there may not be PII in the data. Reasons may include that the data only contains general knowledge not written by or referring to private persons, or that the data consists of fictional text. If there is some other reason, please provide justification in the text box.

*Le Monde newspaper* does contain PII. It is `very likely` to contain generic PII such as names and dates. It is `somewhat likely` to contain numberic PII such as telephone numbers. It is `very likely` to contain sensitive PII such as political opinions, racial or ethic origin, health-related data, and religious or philosophical beliefs. 

# Primary Source Type

Please provide a description for the type of resource. We provide two possible types:

1. Collection
- Collections may contain books or book publishers, scientific articles and journals, news articles, radio programs, clips, movies and documentaries, or podcasts. Other kinds of data collections may also be included. To add a new category, select `other` from the Collection dropdown menu, and add a description in the textbox. 

2. Website
- Websites may include social media, forums, news or magazine websites, wikis, blogs, official websites, or content repositories, archies, and collections. Other kinds of websites may also be included. To add a new category, select `other` from the Collection dropdown menu, and add a description in the textbox. 

If neither of these options appropriately describes the resource, please select `other` and add a description of the resource. 

For example, *Le Monde newspaper* is a `collection` of `news articles`.

# Media Type, Format, Size, and Processing Needs

## Media Type

Please provide information about the format of the language data. This information will help us determine what processing will be necessary to include the resource in the BigScience dataset.

Select whether the language data in the resource is primarily text, audiovisual (from either video or audio recordings), or image data. Media data provided with transcription should select text, then select the transcribed option. PDFs that have pre-extracted text information should select text, while PDFs that need OCR should go into images. Select the latter if you're unsure.

If the data is primarily text, please select what format the text is in from the dropdown menu: `plain text`, `HTML`, `PDF`, `XML`, `mediawiki`, or `other`. If `other`, please enter a text description of the format. Select whether the text was transcribed from another media format and, if so, whether that media format was audiovisual or images. Choose the format of the original data from the dropdown menu, if known.

If the data is primarily audiovisual, please select what format the text is in from the dropdown menu: `mp4`, `wav`, `video`, or `other`. If other, please enter a text description of the format.

If the data is primarily images, please select what format the text is in from the dropdown menu: `JPEG`, `PNG`, `PDF`, `TIFF`, or `other`. If other, please enter a text description of the format.

For example, *Le Monde newspaper* contains `text` data in the following formats: `plain text`, `HTML`, and `PDF`. It is not transcribed data.

## Media Amounts

In order to estimate the amount of data in the dataset or primary source, we need a approximate count of the number of instances and the typical instance size therein. This will help us organize processing and storage requirements. 

Please select what an instance in the resource consists of: `article`, `post`, `dialogue`, `episode`, `book`, or `other`. If other, please enter a text description of an instance. Select an estimate the number of instances in the resource. Finally, select an estimate of the number of words per instance. Select the range that you think best fits the data, even if you are unsure.

For *Le Monde newspaper*, the instances are `articles`, is number of instances is estimated to be `10K<n<100K`, and the number of words per instances is estimated to be `100<n<10,000`. 