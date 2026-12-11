Public Neisseria gonorrhoeae genome assemblies with metadata and resistance calls

File: ng_pathogen_detection_isolates.tsv (tab-separated, one row per genome, 72,808 rows)

Source: NCBI Pathogen Detection, Neisseria gonorrhoeae isolate table with AMRFinderPlus results
(release PDG000000032.723, 14 November 2026), downloaded from the NCBI Pathogen Detection FTP site.
NCBI data are in the public domain. The metadata are what each submitting laboratory entered in
its BioSample record; NCBI only harmonises a few fields and adds the assembly statistics and the
AMRFinderPlus calls. "NULL" means the field is empty in the NCBI export.

Changes made for this dataset:
- Database accession columns (run, sample, assembly, BioProject and NCBI target accessions) were
  removed. Each genome has a neutral genome_id; genomes deposited under the same BioProject share a
  neutral project_code.
- Accession numbers were removed from the isolate_identifiers, sample_name and strain fields; the
  laboratory's own isolate names are kept unchanged.
- Nothing else was edited, filtered or added. Rows are in NCBI's order.

See DATA_DICTIONARY.txt for the columns.
