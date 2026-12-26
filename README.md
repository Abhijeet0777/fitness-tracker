# Fitness tracking — Traindown website mirror

This repository contains the Traindown training-language website and its generated static output. See the [original Traindown documentation](traindown-main/README.md) for attribution and project background.

## Preview
Run `python3 -m http.server 8000 --directory traindown-main/output` from the repository root and open http://localhost:8000.

## Deployment
Azure Static Web Apps serves `traindown-main/output`, the checked-in generated website, without rebuilding. A valid Azure deployment token must be configured in GitHub Actions secrets. Changes to source templates require regenerating the output before deploying.
