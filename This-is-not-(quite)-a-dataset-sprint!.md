# This is not (quite) a dataset sprint!

## At a glance

#### HF Dataset sprints
- Ready-to-use language datasets
- Information about the datasets optional
#### BigScience Catalogue sprints
- Language resources (including datasets) annotated with additional information necessary for good data governance
    - languages and location of speakers
    - Owners and licensing, PII
    - etc.
- Datasets in the HF library can be added to the catalogue as resources, with the required additional information

## What is the difference between the Hugging Face data sprint and the BigScience catalogue sprint?

In November 2020, [Hugging Face](https://huggingface.co/) ran a **community dataset sprint** where contributors could add NLP datasets in a variety of language to its [datasets library](https://huggingface.co/datasets), leading to participants adding 600 ready-to-use processed language datasets in over 40 languages. The goals of this **language resource cataloguing sprint** are substantially different.

The focus of the dataset sprint was to add ready-to-use language datasets that could be downloaded. We did ask for some information in the dataset card, but it was not compulsory and lacked a lot of the information we need for good data governance (private information in the data, owner, location of the speakers, validity of the license, etc.)

The catalogue sprint aims at building a catalogue of language resources here where the focus is to gather all of the information we need for good governance, not only for processed ML-ready datasets but for anything that looks like a promising source of language data. So datasets that are in the HF library will need to be re-annotated with the additional information for example, and we can add e.g. radio stations where we know they have lots of good data even if they haven't made it publicly available for download (in part because we want to follow up with them and see whether they would be up for making it available to us for limited use)