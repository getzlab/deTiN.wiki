## What is deTiN?
The basis of somatic mutation detection is the ability to distinguish between somatic (and
therefore tumor-specific) and germline, or inherited, variants (e.g. SNPs). Typically, this is
performed by comparing, sequencing data from tumor DNA and patient-matched germline
DNA, taken from healthy tissue. In conjunction with our conventional practice of removing
recurrent artifacts through comparison with data from a panel of normal samples, the
tumor/normal sequencing data comparison removes patient-specific inherited variants,
and helps remove alignment and other locus-specific artifacts that affect both samples. This
variant detection paradigm allows for sensitive (generally at the level of >95% for SSNVs)
and specific somatic mutation calling, resulting in a low false positive rate (<0.5 mutations
per megabase).

While such variant detection is both sensitive and specific, the methods rely on the ability
to provide sequencing data from matched healthy tissue free of contaminating tumor
cells. With a significant contamination of malignant cells in the matched germline control,
or tumor-in-normal (TiN) contamination, state-of-the-art detection methods tend to reject
true somatic variants based on the presence of tumor-derived reads supporting the
mutation in the matched healthy tissue. Thus, TiN (the proportion of tumor DNA found in
the normal) can dramatically decrease the sensitivity for mutation detection (i.e. increase
false negative rate), adversely affecting the utility of cancer sequencing data for research
and clinical use. DeTiN, estimates tumor-in-normal contamination (TiN), and improves detection sensitivity when using a contaminated normal.

