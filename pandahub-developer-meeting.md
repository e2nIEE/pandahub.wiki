# Meeting agenda

**30.06.2022**

* data type casting in convert_dataframes_to_dicts: In the current implementation dataframe columns are always cast to their default type. This also means that, e.g. None gets cast to "None", when the column's dtype is str
* why are results not included when nets are written to the database but there are a tests that check that results are the same?