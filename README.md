# ProvenanceTrace Assets

This repository contains the core assets used in the ProvenanceTrace project, which supports traceability and provenance analysis for prompts, phrases, terms, and mappings. It also includes example datasets used in two key experiments.

## Project Structure

### Assets/
Contains essential resources for the ProvenanceTrace system:

- **filler_phrases.json**: List of filler phrases used for prompt normalization and analysis.
- **prompts.json**: Collection of prompts for various traceability tasks.
- **term_list_and_mapping.py**: Python script for term extraction and mapping between terms and their canonical forms.

### examples/
Provides example datasets and experiment documentation:

- **FAV/**: Contains prompts and data for the FAV experiment.
	- `experiments/experiment_data/prompt_datasets/evaluation_prompts_with_categories_single_ticker.json`: Prompts categorized for single ticker evaluation.
- **OWFA/**: Contains prompts and data for the OWFA experiment.
	- `experiments/experiment_data/prompt_datasets/fact_check_prompts_wikipedia_topics.json`: Prompts for fact-checking Wikipedia topics.

## Usage

These assets are intended to be imported and used by the main ProvenanceTrace system for:
- Prompt generation and evaluation
- Term mapping and normalization
- Experiment replication and benchmarking
