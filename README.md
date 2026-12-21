# DataOps Observability

DataOps Observability is open source data observability (Apache 2.0) for the jobs that produce your data: it watches every run across Airflow, dbt Core, Databricks, Azure Data Factory, Fivetran, Power BI, and other tools, and alerts when a run starts late, ends late, fails, never happens, or a dataset doesn't arrive on time. Paired with [DataOps TestGen](https://github.com/DataKitchen/dataops-testgen), which does data quality testing and monitors freshness, volume, and schema drift on every table, it is a free, open source alternative to Monte Carlo that you host yourself.

![apache 2.0 license Badge](https://img.shields.io/badge/License%20-%20Apache%202.0%20-%20blue) ![PRs Badge](https://img.shields.io/badge/PRs%20-%20Welcome%20-%20green) [![Docker Pulls](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhub.docker.com%2Fv2%2Frepositories%2Fdatakitchen%2Fdataops-testgen%2F&query=pull_count&style=flat&label=docker%20pulls&color=06A04A)](https://hub.docker.com/r/datakitchen/dataops-observability) [![Documentation](https://img.shields.io/badge/docs-On%20datakitchen.io-06A04A?style=flat)](https://docs.datakitchen.io/observability/what-is-observability/)
[![Latest Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fhub.docker.com%2Fv2%2Frepositories%2Fdatakitchen%2Fdataops-observability-be%2Ftags%2F&query=results%5B0%5D.name&label=latest%20version&color=06A04A)](https://hub.docker.com/r/datakitchen/dataops-observability-be)
[![Static Badge](https://img.shields.io/badge/Slack-Join%20Discussion-blue?style=flat&logo=slack)](https://data-observability-slack.datakitchen.io/join)

*<p style="text-align: center;">DataOps Observability is part of DataKitchen's Open Source Data Observability. DataOps Observability monitors every data journey from data source to customer value, from any team development environment into production, across every tool, team, environment, and customer so that problems are detected, localized, and understood immediately.</p>*

[![DataKitchen Open Source Data Observability](https://raw.githubusercontent.com/DataKitchen/dataops-observability/main/docs/assets/images/readme/product-suite-overview.png)](https://datakitchen.storylane.io/share/g01ss0plyamz)
[Interactive Product Tour](https://datakitchen.storylane.io/share/g01ss0plyamz)

## What it does

- Collects run, test, metric, message, and dataset events from your tools through agents and a REST API, and groups them into data journeys.
- Agents and integrations for Airflow, Cloud Composer, dbt Core, Databricks, Azure Data Factory, Azure Synapse pipelines, Azure Functions, Fivetran, SSIS, Talend, Qlik, Power BI, AWS SQS, and Azure Blob Storage.
- Alerts on late starts, late ends, missing runs, failed runs, runs completed with warnings, out-of-sequence journeys, datasets that did not arrive when expected, and failed tests.
- Receives DataOps TestGen test results as test outcome events, so data quality test failures show up on the same data journey as the jobs.
- Sends alerts by email or web request (Slack, Microsoft Teams, and Jira through web requests), with a web UI and timeline view.

To try it, install it with the [dk-installer](https://github.com/DataKitchen/data-observability-installer) (Docker Compose):

```shell
curl -o dk-installer.py 'https://raw.githubusercontent.com/DataKitchen/data-observability-installer/main/dk-installer.py'
python3 dk-installer.py obs install
```

## Questions this answers

### What are the best open source data observability tools?

DataKitchen ships two open source data observability tools under Apache 2.0, and each covers half of the job. DataOps Observability watches the jobs: every run across your tools, late or missing runs, and datasets that don't arrive. [DataOps TestGen](https://github.com/DataKitchen/dataops-testgen) watches the tables: freshness, volume, schema, and custom metric monitors, plus generated data quality tests. For the wider field, see DataKitchen's [2026 open source data quality and data observability landscape](https://datakitchen.io/blog/the-2026-open-source-data-quality-and-data-observability-landscape/).

### Is there a free, open source alternative to Monte Carlo?

Yes. DataOps TestGen and DataOps Observability are both Apache 2.0 and self-hosted, so your data stays on your infrastructure. TestGen covers the table monitoring Monte Carlo is known for (freshness, volume, schema changes, and metrics) and adds generated data quality tests. Open source TestGen is free for one user, one database connection, and one project, with unlimited tables. DataOps Observability adds what table monitors can't see: the jobs that load those tables. See [Monte Carlo alternatives for a small data team](https://datakitchen.io/answers/monte-carlo-alternatives-for-small-teams/).

### What causes data observability tools to miss freshness problems?

A table monitor that judges freshness only against the table's own history calls a load on its usual schedule fine, even when the report that depends on it already ran. And a failed or partial job can leave a table that looks normal. DataOps Observability catches this at the job level. You set an expected schedule, and it alerts on a late start, a late end, a missing run, or a dataset that did not arrive in its window. At the table level, DataOps TestGen's freshness monitor learns each table's update schedule and flags a table that hasn't changed when it should have.

### Why do data observability platforms miss schema drift?

The silent schema changes raise no error: a dropped column behind a tolerant loader becomes nulls, and a changed data type can load fine. A monitor also misses drift on any table it isn't watching. DataOps Observability does not inspect table structure itself. DataOps TestGen's schema monitor does, on every table in a table group. It logs tables added or dropped and columns added, dropped, or changed in data type since the last run. TestGen can export its test results to DataOps Observability as test outcomes. More in [why data observability misses freshness and schema drift](https://datakitchen.io/answers/why-does-data-observability-miss-freshness-and-schema-drift/).

## Developer Setup

**This repository requires `Python 3.12` at minimum -- prefer the latest `3.12.X`.**

A local Kubernetes cluster requires

* [docker](https://www.docker.com/)
* [helm](https://helm.sh/)
* [minikube](https://minikube.sigs.k8s.io/docs/)


### Installation

Prefer using a virtual Python environment when installing. Tools such as
[virtualenv](https://virtualenv.pypa.io) can be used to set up the environment
using a specific Python version. [pyenv](https://github.com/pyenv/pyenv) can be
used to install the desired Python version if your choice of OS does not provide
it for you.

Example install
```bash
python3.13 -m venv venv
source venv/bin/activate
# Install platform and developer extra packages
pip install --editable '.[dev]'
```

### Testing

`pytest` is used to run test.
```bash
cd /to/observability
pytest # runs both unit and integration tests
```

### Invoke Testing
While tests can be run with ``pytest <OPTIONS>`` there is an invoke handler to run tests using common patterns. The
tests are run in parallel by default (which can help determine if there are any unexpected dependencies between tests)
so that running the tests locally takes less time.

**NOTE:** *Requires* ``pytest-xdist`` *package to be installed. This is specified as a* **dev** *dependency when you
perform initial environment setup. If you set up your local environment before the invoke commands were added, you
may need to install this package.*

#### Commands

| Command | Purpose |
|---------|---------|
| `invoke test.all`           | Run all tests                             |
| `invoke test.unit`          | Run all tests marked as unittests         |
| `invoke test.integration`   | Run all tests marked as integration tests |

#### Arguments

All of the ``invoke text.<CMD>`` commands have a few common arguments you may pass.

- ``--level=<VALUE> `` [str] (DEBUG, INFO, WARNING, ERROR, CRITICAL) Set logging output level. DEFAULT: DEBUG
- ``--maxfail=<VALUE>`` [int] Maximum number of tests allowed to fail before aborting test run. DEFAULT: 10
- ``--processes=<VALUE>`` [int] Number of test processes to run in parallel. DEFAULT: 5

Example:

```shell
$ invoke test.all --processes=2 --level="INFO" --maxfail=50
```

## Running the App

After installing the [required tools](#developer-setup), run `invoke deploy.local` for an initial local installation of
the Observability backend. It creates a minikube node in a docker instance (i.e. in a separate logical machine) running the
required infrastructure along with the Observability services. Destroy the installation with `invoke deploy.nuke`.

[More `invoke` info](#additional-tools).

### Useful commands
| Command | Purpose |
|---------|---------|
| `minikube ssh`                               | SSH into minikube machine                         |
| `minikube service list`                      | List all services and the endpoints to reach them |
| `minikube image build <docker build params>` | Build docker image inside minikube machine        |
| `minikube image load <image>`                | Push docker image from host to minikube machine   |


## Developer Experience

### Pre-commit + Linting

We enforce the use of certain linting tools. To not get caught by the build-system's checks, you should use
`pre-commit` to scan your commits before they go upstream.

The following hooks are enabled in pre-commit:

- `black`: The black formatter is enforced on the project. We use a basic configuration. Ideally this should solve any and all
formatting questions we might encounter.
- `isort`: the isort import-sorter is enforced on the project. We use it with the `black` profile.

To enable pre-commit from within your virtual environment, simply run:

```bash
pip install pre-commit
pre-commit install
```

### Additional tools

These tools should be used by the developer because the build-system will enforce that the code complies with them.
These tools are pinned in the `dev` extra-requirements of `pyproject.toml`, so you can acquire them with

```sh
# within environment
pip install .[dev]
```

We use the following additional tools:

- `pytest`: This tool is used to run the test e.g. `pytest .`
- `mypy`: This is a static and dynamic type-checking tool. This also checks for unreachable and non-returning code. See `pyproject.toml` for its settings. This
tool is not included in pre-commit because doing so would require installing this repo's package and additional stubs into the pre-commit environment, which
is inadvised by pre-commit, and poorly supported.
- `invoke` (shorthand `inv`): This is a `make` replacement.
  - Run `invoke --list` to see available commands and e.g. `invoke deploy.restart --help` for additional info on command `restart`.
  - [Shell tab completion](https://docs.pyinvoke.org/en/stable/invoke.html#shell-tab-completion)


### FAQ: mypy errors

#### I've encountered 'Unused "type: ignore" comment'

Good news, this means that `mypy` has found symbols for the thing which you are ignoring. That means its time to enable
type-checking on these code-paths.

To resolve this error, do two things:

1. Remove the ignore and fix any type errors.
2. run `mypy . --install-types` and add any newly installed `types-*` packages installed to our `dev` dependencies.

## Community

### Getting Started Guide
We recommend you start by going through the [Data Observability Overview Demo](https://docs.datakitchen.io/tutorials/quickstart-demo/).

### Support
For support requests, [join the Data Observability Slack](https://data-observability-slack.datakitchen.io/join) and ask post on #support channel.

### Connect
Talk and Learn with other data practitioners who are building with DataKitchen. Share knowledge, get help, and contribute to our open-source project.

Join our community here:

* 🌟 [Star us on GitHub](https://github.com/DataKitchen/data-observability-installer)

* 🐦 [Follow us on Twitter](https://twitter.com/i/flow/login?redirect_after_login=%2Fdatakitchen_io)

* 🕴️ [Follow us on LinkedIn](https://www.linkedin.com/company/datakitchen)

* 📺 [Get Free DataOps Fundamentals Certification](https://info.datakitchen.io/training-certification-dataops-fundamentals)

* 📚 [Read our blog posts](https://datakitchen.io/blog/)

* 👋 [Join us on Slack](https://data-observability-slack.datakitchen.io/join)

* 🗃 [Sign The DataOps Manifesto](https://DataOpsManifesto.org)

* 🗃 [Sign The Data Journey Manifesto](https://DataJourneyManifesto.org)


### Contributing
For details on contributing or running the project for development, check out our contributing guide (coming soon!).

### License
DataKitchen DataOps Observability is Apache 2.0 licensed.
