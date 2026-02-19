# GitLab CI Templates

![GitLab CI](https://img.shields.io/badge/GitLab%20CI-Templates-orange?logo=gitlab)
![License](https://img.shields.io/badge/License-MIT-green)
![Templates](https://img.shields.io/badge/Templates-9-blue)

Reusable GitLab CI/CD pipeline templates for infrastructure, application CI/CD, security scanning, and deployment automation. Features DAG optimization, caching, artifact management, and multi-environment support.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Templates](#templates)
- [Quick Start](#quick-start)
- [Template Inheritance](#template-inheritance)
- [Caching Strategy](#caching-strategy)
- [Environments](#environments)
- [Auto DevOps](#auto-devops)
- [Contributing](#contributing)
- [License](#license)

## Overview

Each template provides:

- **`extends:`** for template inheritance
- **`rules:`** for conditional execution
- **`cache:`** optimized per language/tool
- **`artifacts:`** with reports for MR integration
- **`needs:`** for DAG-based optimization
- **`parallel:`** for concurrent job execution
- **Environment** management with review apps

## Prerequisites

- GitLab >= 16.0
- GitLab Runner with Docker executor
- Container registry access

## Project Structure

```
gitlab-ci-templates/
├── .gitlab-ci/
│   ├── docker.yml
│   ├── terraform.yml
│   ├── ansible.yml
│   ├── helm.yml
│   ├── node.yml
│   ├── python.yml
│   ├── security.yml
│   ├── kubernetes.yml
│   └── pages.yml
├── .gitlab-ci.yml
├── examples/
│   ├── microservice/
│   ├── terraform-project/
│   └── full-stack/
└── README.md
```

## Templates

| Template | Stages | Description |
|----------|--------|-------------|
| **docker.yml** | build, scan, push | Docker image build, scan, push |
| **terraform.yml** | validate, plan, apply | Complete IaC workflow |
| **ansible.yml** | lint, test | ansible-lint and Molecule |
| **helm.yml** | lint, test, deploy | Chart validation and deployment |
| **node.yml** | test, build, publish | Node.js CI/CD |
| **python.yml** | test, build, publish | Python CI/CD |
| **security.yml** | scan | SAST, DAST, dependency scan |
| **kubernetes.yml** | deploy | kubectl/helm deployment |
| **pages.yml** | deploy | GitLab Pages documentation |

## Quick Start

```yaml
include:
  - local: '.gitlab-ci/docker.yml'
  - local: '.gitlab-ci/security.yml'
  - local: '.gitlab-ci/kubernetes.yml'

variables:
  DOCKER_IMAGE: $CI_REGISTRY_IMAGE
  K8S_NAMESPACE: my-app

stages:
  - build
  - scan
  - deploy
```

## Template Inheritance

```yaml
.docker_build:
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

build:
  extends: .docker_build
  stage: build
  script:
    - docker build -t $DOCKER_IMAGE:$CI_COMMIT_SHA .
    - docker push $DOCKER_IMAGE:$CI_COMMIT_SHA
```

## Caching Strategy

```yaml
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/
  policy: pull-push
```

## Environments

```yaml
deploy_staging:
  stage: deploy
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy_production:
  stage: deploy
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_TAG
  when: manual
```

## Auto DevOps

```yaml
include:
  - template: Auto-DevOps.gitlab-ci.yml

variables:
  AUTO_DEVOPS_BUILD_IMAGE_CNB_ENABLED: "true"
  POSTGRES_ENABLED: "true"
```

## Contributing

1. Fork the repository
2. Add or improve templates
3. Test in a project pipeline
4. Submit a Merge Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
