# scripts/

Commands, notebooks, and scripts used in the analysis, plus the analysis log below. For web tools, the log is the method: record enough that someone else could repeat the step and get the same result.

## Analysis log

| Step | Tool and version or access date | Input | Key parameters | Output |
|---|---|---|---|---|
| 2 | [NCBI tBLASTn, web, YYYY-MM-DD] | `data/query_...fasta` | [database: wgs; organism: taxon; matrix; E-value threshold] | `results/blast/tblastn_...` |
| 4 | [NCBI BLASTp, web, 2026-11-03] | `data/novel_...fasta` | [database: nr] | `results/blast/blastp_...` |
| 5 | [MEGA, 12.1] | `CAR8053950.1 unnamed protein product.fasta` | Align, protein, Align by ClustalW | `results/msa/...` |
| 6 | [MEGA, 12.1] | `CAR8053950.1 unnamed protein product` | construct/test Maximum Likelihood Tree, WAG +G + I  | `results/tree/...` |
| 7 | [MEGA, 12.1] |                           | construct/test Maximum Likelihood Tree, Test of phylogeny parameter: Bootstrap, 500 | `results/tree/...`|
| 8 | [Pymol, version 3.1.6.1] | `fold_2026_11_lav_weevil_model_0.cif` | PyMOL>select cat_motif, pepseq WIDMNE | `results/structure/...` |
