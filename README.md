# PostHog Helm Chart

[![Latest release of the Helm chart](https://img.shields.io/badge/dynamic/yaml.svg?label=Helm%20chart%20version&url=https://posthog.github.io/charts-clickhouse/index.yaml&query=$.entries.posthog[:1].version&logo=helm)](https://github.com/PostHog/charts-clickhouse)
[![Latest release app version](https://img.shields.io/badge/dynamic/yaml.svg?label=App%20version&url=https://posthog.github.io/charts-clickhouse/index.yaml&query=$.entries.posthog[:1].appVersion)](https://github.com/PostHog/posthog)
[![MIT License](https://img.shields.io/badge/License-MIT-red.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Community](https://img.shields.io/badge/PostHog_chat-slack-blue?logo=slack)](https://posthog.com/questions)

🦔 [PostHog](https://posthog.com/) is a developer-friendly, open-source product analytics suite.

This Helm chart bootstraps a [PostHog](https://posthog.com/) installation on a [Kubernetes](http://kubernetes.io) cluster using the [Helm](https://helm.sh) package manager.

## ⚠️ Important Notice

**As of May 2023, [PostHog no longer supports Kubernetes deployments](https://posthog.com/blog/sunsetting-helm-support-posthog).** This decision doesn't impact open source ("Hobby") users on [Docker Compose deployments](https://posthog.com/docs/self-host).

Security updates will continue until May 2024.

## Prerequisites

- Kubernetes >=1.24 <= 1.26
- Helm >= 3.7.0

## Installation

### Using OCI Registry (GitHub Container Registry)

This chart is published to GitHub Container Registry (GHCR) as an OCI artifact. You can install it directly from the OCI registry:

```bash
# Login to GitHub Container Registry
helm registry login ghcr.io

# Install PostHog
helm install posthog oci://ghcr.io/<owner>/posthog --version <version>
```

Replace `<owner>` with your GitHub username or organization name, and `<version>` with the desired chart version.

### Using Helm Repository (Traditional Method)

```bash
# Add the Helm repository
helm repo add posthog https://posthog.github.io/charts-clickhouse
helm repo update

# Install PostHog
helm install posthog posthog/posthog
```

For detailed deployment instructions for major cloud service providers and on-premise deploys, see the [official documentation](https://posthog.com/docs/self-host).

## Configuration

The chart is highly configurable. See the [values.yaml](charts/posthog/values.yaml) file for all available configuration options.

For detailed configuration examples, see the [PostHog Helm Chart README](charts/posthog/README.md).

## CI/CD

This repository includes GitHub Actions workflows for:

- **Linting**: Validates Helm templates
- **Unit Testing**: Tests Helm templates with helm-unittest
- **Integration Testing**: End-to-end tests on k3s and cloud platforms
- **OCI Publishing**: Automatically publishes charts to GitHub Container Registry on push to `main` branch

### Publishing to OCI Registry

The chart is automatically published to GitHub Container Registry when:
- Changes are pushed to the `main` branch
- A new release is created

The published chart can be found at: `ghcr.io/<owner>/posthog:<version>`

## Development

We welcome all contributions to the community, but no longer offer any support.

### Testing

This repo uses several types of test suite targeting different goals:

- **lint tests**: to verify if the Helm templates can be rendered without errors
- **unit tests**: to verify if the rendered Helm templates are as we expect
- **integration tests**: to verify if applying the rendered Helm templates against a Kubernetes target cluster gives us the stack and PostHog installation we expect

#### Lint tests

```bash
helm lint --strict --set "cloud=local" charts/posthog
```

#### Unit tests

Install the helm-unittest plugin:

```bash
helm plugin install https://github.com/quintush/helm-unittest --version 0.2.8
```

Run the test suite:

```bash
helm unittest --helm3 --strict --file 'tests/*.yaml' --file 'tests/clickhouse-operator/*.yaml' charts/posthog
```

Update snapshots:

```bash
helm unittest --helm3 --strict --file 'tests/*.yaml' --file 'tests/**/*.yaml' charts/posthog -u
```

#### Integration tests

- [kubetest](ci/kubetest): Verifies rendered Helm templates against a Kubernetes cluster
- [k6](ci/k6): HTTP tests for reliability, performance and compliance
- [e2e - k3s](.github/workflows/test-helm-chart.yaml): Helm install/upgrade on local k3s cluster
- [e2e - Cloud Platforms](.github/workflows/): Tests on AWS, DigitalOcean, and GCP

### Running k3s for tests locally

```bash
# Install k3s without system daemon
curl -sfL https://get.k3s.io | INSTALL_K3S_SKIP_ENABLE=true sh

# Run k3s manually, disabling conflicting services
sudo k3s server --write-kubeconfig-mode 644 --disable traefik --docker --disable-network-policy

# Deploy the chart
helm upgrade --install -f ci/values/k3s.yaml --timeout 20m --create-namespace --namespace posthog posthog ./charts/posthog --wait --wait-for-jobs --debug

# Prepare the data/environment
./ci/setup_ingestion_test.sh

export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
export POSTHOG_API_ADDRESS=$(kubectl get svc -n posthog posthog-web -o jsonpath="{.spec.clusterIP}")
export POSTHOG_EVENTS_ADDRESS=$(kubectl get svc -n posthog posthog-events -o jsonpath="{.spec.clusterIP}")
export "POSTHOG_API_ENDPOINT=http://${POSTHOG_API_ADDRESS}:8000"
export "POSTHOG_EVENT_ENDPOINT=http://${POSTHOG_EVENTS_ADDRESS}:8000"
export "SKIP_SOURCE_IP_ADDRESS_CHECK=true"

# Run test
k6 run ci/k6/ingestion-test.js
```

### Release

To release a new chart, bump the `version` in `charts/posthog/Chart.yaml`. We use [Semantic Versioning](https://semver.org/):

- **MAJOR** version when you make incompatible API changes
- **MINOR** version when you add functionality in a backwards compatible manner
- **PATCH** version when you make backwards compatible bug fixes

Charts are automatically published to OCI registry on push to the `main` branch via GitHub Actions.

## Changelog

We documented detailed changes for each major release in our [upgrade notes](https://posthog.com/docs/self-host/deploy/upgrade-notes).

## What's next?

To continue using PostHog, you have two options:

### Using PostHog Cloud (Recommended)

We strongly encourage users to move to PostHog Cloud wherever possible so that they always have the latest features and the full benefit of official support. It usually works out much cheaper, too.

PostHog Cloud is SOC 2 compliant and available with either EU or US hosting options. If you already have a self-hosted instance, you can [migrate to PostHog Cloud](https://posthog.com/docs/migrate/migrate-between-posthog-instances).

### Self-hosting PostHog

If you want to continue using a self-hosted PostHog deployment then you do so without support.

We **strongly recommend** following the [official instructions](https://posthog.com/docs/self-host) to deploy PostHog if you must self-host. Most people who modify or use a non-standard way of running this chart run into issues, which we are unable to help with.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support, please visit:
- [PostHog Documentation](https://posthog.com/docs)
- [PostHog Community](https://posthog.com/questions)
- [GitHub Issues](https://github.com/PostHog/charts-clickhouse/issues)
