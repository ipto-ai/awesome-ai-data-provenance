# Awesome AI Data Provenance [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Dataset documentation, lineage, quality checks and privacy review for AI training data.

A reviewer withdraws one example. Can you find every training split, derived label and experiment that used it? Record the allowed purpose separately from the file identity. Matching bytes alone cannot prove permission.

## Contents

- [Describe a delivery](#describe-a-delivery)
- [Version files and splits](#version-files-and-splits)
- [Follow a record through a pipeline](#follow-a-record-through-a-pipeline)
- [Validate a batch](#validate-a-batch)
- [Privacy review](#privacy-review)
- [Related lists](#related-lists)
- [About](#about)

## Describe a delivery

- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) - Document who collected examples, why they were gathered and how corrections will reach users.
- [Dataset cards](https://huggingface.co/docs/hub/datasets-cards) - Publish intended uses, limitations and licensing metadata alongside a dataset.
- [Croissant](https://github.com/mlcommons/croissant) - Describe files, record sets and fields in a machine-readable machine learning dataset description.
- [Frictionless](https://github.com/frictionlessdata/frictionless-py) - Describe and validate tabular resources as a portable data package.
- [W3C PROV overview](https://www.w3.org/TR/prov-overview/) - Represent the people, activities and entities involved in creating a derivative.

## Version files and splits

- [DVC](https://github.com/treeverse/dvc) - Associate a revision of code with the exact data used by its pipeline.
- [lakeFS](https://github.com/treeverse/lakeFS) - Review and branch changes to object storage before promoting a dataset revision.
- [DataLad](https://github.com/datalad/datalad) - Track relationships between datasets and the commands that produced new files.
- [Datasets](https://github.com/huggingface/datasets) - Load a pinned revision and inspect how transformations affect a split.
- [C2PA Rust SDK](https://github.com/contentauth/c2pa-rs) - Read media provenance manifests and distinguish recorded edits from claims about training rights.

## Follow a record through a pipeline

- [OpenLineage](https://github.com/OpenLineage/OpenLineage) - Capture which jobs read a dataset and which outputs they wrote.
- [OpenMetadata](https://github.com/open-metadata/OpenMetadata) - Investigate downstream dependencies and locate owners when a table changes.
- [DataHub](https://github.com/datahub-project/datahub) - Explore lineage across data platforms and trace the impact of an upstream correction.

## Validate a batch

- [Pandera](https://github.com/unionai-oss/pandera) - Check dataframe types, ranges and constraints before a batch reaches training.
- [Great Expectations](https://github.com/fivetran/great_expectations) - Define recurring expectations and retain validation results across deliveries.
- [Deequ](https://github.com/awslabs/deequ) - Run completeness and uniqueness checks over large tables in Spark.
- [NeoMundi Evidence Gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) - Checks the integrity of exported AI runtime evidence archives against a published specification and conformance corpus.

## Privacy review

- [Presidio](https://github.com/data-privacy-stack/presidio) - Flag potential personal identifiers for review and test redactions on synthetic examples.
- [OpenDP](https://github.com/opendp/opendp) - Design private aggregate releases with explicit assumptions and privacy budgets.
- [Opacus](https://github.com/meta-pytorch/opacus) - Account for privacy loss while training a PyTorch model with differential privacy.
- [TensorFlow Privacy](https://github.com/tensorflow/privacy) - Study private optimization and its effect on training utility.
- [Google differential privacy](https://github.com/google/differential-privacy) - Compare mechanisms for releasing statistics while limiting individual contributions.

**Try a delivery check.** Follow [The Data Merchants, Chapter 9](https://github.com/ipto-ai/the-data-merchants#try-chapter-9-with-the-tools) and [change one invoice amount in a copy](https://github.com/ipto-ai/dmt-cli#check-the-delivery-from-the-data-merchants). The fingerprint catches the edit. Which records would you need to identify every training run that used the earlier version?

## Related lists

[RL Environments](https://github.com/ipto-ai/awesome-rl-environments#readme) · [Human Feedback](https://github.com/ipto-ai/awesome-human-feedback#readme) · [Agent Evaluation](https://github.com/ipto-ai/awesome-agent-evaluation#readme)

## About

Maintained by [Dipankar Sarkar](https://github.com/dipankar) and [IPTO](https://github.com/ipto-ai) contributors. IPTO builds [dmt-cli](https://github.com/ipto-ai/dmt-cli) and has an interest in this field. Selection and descriptions were prepared with AI assistance. Linked projects and datasets have their own terms. Inclusion does not establish permission to train on a dataset.

[Suggest a resource](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Release plan](RELEASES.md) · [CC0](LICENSE)

[Shared IPTO roadmap](https://github.com/ipto-ai/.github/blob/main/ROADMAP.md#one-delivery-across-11-projects) · [Trace a signed shard to its permission and correction records](https://github.com/ipto-ai/awesome-ai-data-provenance/issues/3)
