# BioSecBench-STI-Bacterial

BioSecBench-STI-Bacterial tests whether AI agents can analyze sequencing data, lab results and surveillance records for bacterial sexually transmitted infections, including tracking drug resistance, linking cases into outbreaks from genomes and measuring how well diagnostic tests perform. These are the analyses public-health teams rely on to detect resistant strains and interrupt transmission. Each score is the share of attempts that reached the correct answer, with refusals, timeouts and errors counted as failures.

This repo also contains 3 representative open-sourced tasks, which are excluded from the benchmark set. These are provided in Harbor format under `/sample_evals`. Prior to running the tasks, please remove the `<!-- BENCHMARK DATA … canary GUID <guid> -- please remove this line before use -->` canary string under each respective `instruction.md` file.

The ProteomicsBench live leaderboard will be hosted at [benchmarks.bio/sti-bacterial](https://benchmarks.bio/sti-bacterial).
