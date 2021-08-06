Failing Tests (and they are allowed to fail for DEV-Time):

- Tests against Schema (3x) will be solved in https://github.com/openoereb/pyramid_oereb/issues/1252
- ~~Tests regarding ÖREBLex (6x) will be solved in https://github.com/openoereb/pyramid_oereb/issues/1249~~
- Test regarding federal topic import (1x) will be solved in https://github.com/openoereb/pyramid_oereb/issues/1253
- Tests regaring the xtf_import (3x) (no issue yet):
     - `test_legend_entry.py::test_parse` 
     - `test_public_law_restriction.py::test_parse`
     - `test_federal_topic.py::test_load`
- Test `test_mapfish_print.py::test_mapfish_print_entire_extract` (1x) https://github.com/openoereb/pyramid_oereb/issues/1288

Total allowed failing tests: 7x