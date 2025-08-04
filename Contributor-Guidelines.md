For issues, bug reports, and feature requests, [file a GitHub issue](https://github.com/rimonim/embedplyr/issues). For support or other inquiries, feel free to contact the maintainer by email at [info@ds4psych.com](mailto:info@ds4psych.com). 

However, the best way to get something changed is to do it yourself. We welcome contributions! Please make small, incremental changes. New functions should be single operations that a user might want to perform in a wide range of circumstances. Always consider whether your addition could be split into multiple modular components. All functions should be compatible with embeddings objects and tidy dataframes, and be appropriate for use with pipes.

### Suggested Roxygen and Devtools workflow

- Follow the fundamental development workflow described in [R Packages (2e)](https://r-pkgs.org/workflow101.html#sec-workflow101-load-all): make small changes, test-drive with `load_all()`, and ensure that all features are covered by unit tests. 
- All documentation should be in the source-code following the roxygen2 format: https://github.com/yihui/roxygen2#why-use-roxygen2
- Document at minimum the description, return, param, and examples. When applicable, include academic citations.
- Make sure to add roxygen @export tag for publicly facing function (don't edit NAMESPACE manually).

Before commiting anything:

- Call `document()`.
- Ensure that `check()` runs with no errors or warnings.

### Style Guide

Please follow the [tidyverse style guide](https://style.tidyverse.org/), with the following exceptions:

- Functions designed to be used with quanteda objects should follow [quanteda naming conventions](https://github.com/quanteda/quanteda/wiki/Style-guide), or have aliases that do (e.g. `textstat_embedding`).
- Use the [APA style](http://owll.massey.ac.nz/referencing/referencing-journals-in-apa.php) for references in the documentation.