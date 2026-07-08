# Project Coprolite Viromes

This repository contains project code across `metagenomic_pipeline/` and
`genomic_pipeline/`.

## Pipelines

- `metagenomic_pipeline/`: reads in public human gut metagenomic data, performs
  QC and host read removal, assembles contigs, identifies and annotates viral
  and phage sequences, and collects downstream counts.
- `genomic_pipeline/`: identifies complete viral genomes from assembled
  contigs, aggregates CheckV outputs, calls genes, clusters viral genomes, and
  annotates network and lifestyle summaries.

## Citation

See `CITATION.cff` for citation metadata.

## License

See `LICENSE`.
