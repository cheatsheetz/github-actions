# GitHub Actions Cheat Sheet

## Workflow Syntax
```yaml
name: CI/CD Pipeline
on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 2 * * *'
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment to deploy'
        required: true
        default: 'staging'
        type: choice
        options: [ staging, production ]

env:
  NODE_VERSION: '18'

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [16, 18, 20]
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: 'npm'
      - run: npm ci
      - run: npm test
      
  build:
    needs: test
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.version.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      - id: version
        run: echo "version=$(date +'%Y.%m.%d')-${{ github.sha }}" >> $GITHUB_OUTPUT
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with:
          name: dist-files
          path: dist/

  deploy:
    needs: [test, build]
    runs-on: ubuntu-latest
    environment: 
      name: ${{ github.event.inputs.environment || 'staging' }}
      url: https://${{ steps.deploy.outputs.url }}
    steps:
      - uses: actions/download-artifact@v3
        with:
          name: dist-files
          path: dist/
      - id: deploy
        run: echo "url=staging.myapp.com" >> $GITHUB_OUTPUT
```

## Secrets and Variables
```yaml
jobs:
  deploy:
    steps:
      - name: Deploy with secrets
        env:
          API_KEY: ${{ secrets.API_KEY }}
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
        run: |
          echo "Deploying with API key"
          deploy.sh --api-key="$API_KEY"

  configure:
    steps:
      - name: Use environment variables
        env:
          APP_ENV: ${{ vars.APP_ENV }}
          DEBUG: ${{ vars.DEBUG }}
        run: |
          echo "Environment: $APP_ENV"
          echo "Debug mode: $DEBUG"
```

## Docker Integration
```yaml
jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

## Custom Actions
```yaml
# action.yml (Composite Action)
name: 'Deploy Application'
description: 'Deploy application to environment'
inputs:
  environment:
    description: 'Target environment'
    required: true
  api-key:
    description: 'API key for deployment'
    required: true
runs:
  using: 'composite'
  steps:
    - run: |
        echo "Deploying to ${{ inputs.environment }}"
        deploy.sh --env=${{ inputs.environment }} --api-key=${{ inputs.api-key }}
      shell: bash

# Usage
- uses: ./.github/actions/deploy
  with:
    environment: production
    api-key: ${{ secrets.API_KEY }}
```

## Official Links
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Marketplace](https://github.com/marketplace/actions/)