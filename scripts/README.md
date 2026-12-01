# scripts/

Commands, notebooks, and scripts used in the analysis, plus the analysis log below. For web tools, the log is the method: record enough that someone else could repeat the step and get the same result.

## Analysis log

| Step | Tool and version or access date | Input | Key parameters | Output |
|---|---|---|---|---|
| 2 | [NCBI tBLASTn, web, 2026-11-03] | `P10253.4 ` | [database: nr/nt; organism: Insecta matrix: BLOSOM62 E-value threshold: 0.05] | `results/blast/...` |
| 4 | [NCBI BLASTp, web, 2026-11-03] | `CAR8053950.1 unnamed protein product.fasta` | [database: nr] | `results/blast/...` |
| 5 | [MEGA, 12.1] | `CAR8053950.1 unnamed protein product.fasta` | Align, protein, Align by ClustalW | `results/msa/...` |
| 6 | [MEGA, 12.1] | `CAR8053950.1 unnamed protein product` | construct/test Maximum Likelihood Tree, WAG +G + I  | `results/tree/...` |
| 7 | [MEGA, 12.1] |  clustal alignment.fas | construct/test Maximum Likelihood Tree, Test of phylogeny parameter: Bootstrap, 500 | `results/tree/...`|
| 8 | [Pymol, version 3.1.6.1] | `fold_2026_11_lav_weevil_model_0.cif` | PyMOL>select cat_motif, pepseq WIDMNE | `results/structure/...` |
