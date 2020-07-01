Welcome to the cmdc-tools wiki!

This hosts the developer documentation.

Start here if you'd like to contribute to the project -- we'd love to have you!

## Creating a scraper

Let's talk about scrapers

To create a scraper, do the following:

- [ ] Clone the repository and create a branch for your scraper. The branch name should indicate the geography or data source that is being scraped
- [ ] Create a Python file for the scraper.
    - [ ] Find a home for your scraper
        - If you are scraping a US county or state government dashboard, please check `src/cmdc_tools/datasets/official` and see if there is a folder for the county's state. If there is, please use that folder. If not, please create a new folder using the state's two letter abbreviation and add an `__init__.py` file to that new directory
        - If you are scraping another data source please create a directory in `src/cmdc_tools/datasets` that represents your data source. See the other directory names in the `datasets` directory for examples. Create an `__init__.py` file in your new directory
    - [ ] Create the python file: it doesn't matter too much what your file name is called. We've either put code directly in the `__init__.py` file or in a file named `data.py`
- [ ] Create a class for your scraper
    - [ ] Determine the subclass you should use. The file `src/cmdc_tools/datasets/base.py` has two main classes:
        1. `DatasetBaseNoDate`: use this subclass if your scraper is getting whatever data is avaialable when the scraper runs.
        2. `DatasetBaseNeedsDate`: use this parent class if your scraper can obtain data as of a date in the past. For example, if you are downloading files from a government website and the files have dates
    - [ ] Fill in class level attributes:
        - `source: str` -- A url to the source's website
        - `data_type: str` -- The type of data that is being scraped. If you are collecting information on COVID related counts (such as cases, hospitalizations, tests, etc.) use `"covid"`. Otherwise use `"general"` and we will help determine the
        - For a US county scraper, you must include the following class level attributes:
            - `state_fips: int` -- An integer containing the county's state FIPS code. We use the `us` library to look this up for us based on the county name (see the example below)
            - `has_fips: bool` -- A boolean indicating if the scraper produces a DataFrame with a column named `fips` containing the fips code for geography. If this is `False`, the scraper **must** have a column named `county` containing county names
    - [ ] Create the `get` method. This method is responsible for fetching the data and returning a DataFrame.
        - For COVID data scrapers, the DataFrame must include the following columns:
            - `vintage: Timestamp` --  this must be `pd.Timestamp.utcnow().normalize()`
            - `dt: Timestamp` -- The date for which the data is valid
            - `county: str` OR `fips: int` -- The indicator for the geography. See discussion of `has_fips` above
            - `variable: str`-- A string containing variable names. For a list of valid variable names, see the `covid_us` endpoint of the api
            - `value: number`: the value of the `variable` in the `county/fips` on a date `dt` as of `vintage`
        - For other scrapers, please reach out to us for help structuring the data
- [ ] Add your scraper to the correct namespaces.
    - Your scraper **must** be listed in `src/cmdc_tools/datasets/__init__.py`
    - If your dataset is inside one or more subdirectories of `datasets`, is must also be listed in each subdirectory's `__init__.py` file. See other scrapers as examples
- [ ] Make sure tests pass. At the root of the repository run the following:
    - `black src`
    - `pytest src`
