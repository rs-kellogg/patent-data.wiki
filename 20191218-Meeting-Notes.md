# Action Items

## Jianxian and Chen

* Download pre-1976 patent image tar files, one per decade from the [USPTO Data Sets website](https://patents.reedtech.com/pgyb.php#15874)
* Try out different OCR engines:
    * [Abbyy Finereader](https://www.abbyy.com/en-us/finereader/pro-for-mac/), 
    * [Omnipage](https://www.kofax.com/Products/omnipage), 
    * [Tesseract](https://github.com/tesseract-ocr/tesseract), 
    * [AWS Textract](https://aws.amazon.com/textract/), 
    * [Google Cloud Vision](https://cloud.google.com/vision/)
* Focus on them in the order given, I can help you with the last three if you find there are roadblocks.

## Ioannis:

* Assemble structured data from USPTO sources
* Measure data quality using a sample


## Will:

* Create database with following fields

    * USPT patent id (issue number)
    * Patent title
    * Patent Grant date
    * Application filed date
    * Names of inventors (1 or more)
    * Addresses of inventors (city/state)
    * Assignee Names (1 or mroe)
    * Counts of number of assignees and number of inventors
    * Citations of other patents (Post 1947 is different from pre-1947)
    * Assignments to technology classes (merged in from a different source)

* See how easy it is to split off the claims from the description
* Get write access to AWS S3 bucket to team members
* Look into Google Big Query dataset (may have international patents)
