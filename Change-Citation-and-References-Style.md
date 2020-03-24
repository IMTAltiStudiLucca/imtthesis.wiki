The citation style can be changed from `author-year` to for example `apa` as follows:

In the `phdimt.cls` edit as shown below:

```latex
\usepackage[backend=biber,natbib=true,style=authoryear]{biblatex}

% becomes 

\usepackage[backend=biber,natbib=true,style=apa]{biblatex}
```

For more details on possible variations and other styles see [this guide](https://www.overleaf.com/learn/latex/Biblatex_citation_styles)


- **ACS**: `chem-acs`
- **Nature** 	`nature`
- **Science** 	`science`
- **IEEE** 	`ieee`
- **Chicago** 	`chicago-authordate`
- **MLA** 	`mla`
- **APA** 	`apa`