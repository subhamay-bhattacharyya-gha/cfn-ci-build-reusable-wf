# GitHub  Workflow: ClouudFormation CI Build

<!-- Row 1: Status - Most Important -->
[![Release](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf/actions/workflows/release.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)&nbsp;[![GitHub Action](https://img.shields.io/badge/GitHub-Action-blue?logo=github)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/github/languages/top/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-ff9900?logo=amazon&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf)](https://github.com/subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/23c1ca0fe4355707a9aacc88d297d4fe/raw/cfn-ci-build-reusable-wf.json)](https://gist.github.com/bsubhamay/23c1ca0fe4355707a9aacc88d297d4fe)

A reusable GitHub Actions workflow for deploying and cleaning up CloudFormation stacks with random suffix generation for CI environments.

## Workflow: CloudFormation CI Build

### Workflow Description

This reusable workflow automates the deployment and cleanup of AWS CloudFormation stacks. It generates a unique CI suffix to avoid stack name collisions, deploys the CloudFormation stack with specified templates and parameters, and automatically cleans up the stack after successful deployment.

**Workflow Features:**

- Automatic generation of unique 10-character random suffix for stack naming
- Deploys CloudFormation stacks using the [cfn-deploy-wf](https://github.com/subhamay-bhattacharyya-gha/cfn-deploy-wf) workflow (pinned to `v1.5.0`)
- Optional CloudFormation parameter overrides, merged over the parameters file at deploy time
- Cleans up stacks using the [cfn-delete-wf](https://github.com/subhamay-bhattacharyya-gha/cfn-delete-wf) workflow on successful deployment
- AWS OIDC authentication support for secure credential-less deployments (AWS settings come from the caller's GitHub environment)

---

## Inputs

| Name                 | Description                                                                                                                                                        | Required | Default |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|
| `environment`        | GitHub environment name used for the jobs (supplies the AWS variables and secrets)                                                                                 | No       | `ci`    |
| `stack-name`         | Base CloudFormation stack name (a 10-character random suffix is appended)                                                                                          | Yes      | —       |
| `template-file`      | Path to CloudFormation template file in the calling repository                                                                                                     | Yes      | —       |
| `parameters-file`    | Path to CloudFormation parameters JSON file in the calling repository                                                                                              | Yes      | —       |
| `parameter-overrides`| JSON object of parameter overrides merged over the parameters file, e.g. `{"ArtifactObjectVersion":"abc123"}`. Values must be strings, numbers or booleans.        | No       | `"{}"`  |

Values that are only known at runtime (for example an S3 object version ID produced by an earlier step) can be passed through `parameter-overrides` instead of being committed to the parameters file.

---

## Example Usage

```yaml
name: Deploy CloudFormation Stack

on:
  push:
    branches:
      - feature/**
    paths:
      - 'templates/**'

jobs:
  deploy:
    uses: subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf/.github/workflows/ci.yaml@main
    with:
      environment: ci
      stack-name: my-vpc-stack
      template-file: templates/vpc-networking.yaml
      parameters-file: parameters/vpc-params.json
```

### Passing parameter overrides

```yaml
jobs:
  package:
    runs-on: ubuntu-latest
    outputs:
      version-id: ${{ steps.upload.outputs.version-id }}
    steps:
      # ... upload the artifact to a versioned S3 bucket and set version-id ...

  deploy:
    needs: package
    uses: subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf/.github/workflows/ci.yaml@main
    with:
      stack-name: aws-lambda-layer-boto3-common
      template-file: templates/layer.yaml
      parameters-file: parameters/layer-params.json
      parameter-overrides: '{"ArtifactObjectVersion":"${{ needs.package.outputs.version-id }}"}'
```

Keys in `parameter-overrides` replace matching entries from the parameters file; keys not in the file are added. Callers that omit the input get no overrides.

## License

MIT
