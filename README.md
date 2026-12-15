# deploy-workflow

Gemeinsamer `workflow_call`-Workflow für das Ausrollen von Apps auf `nuernberg-16gb`.
Enthält nichts Geheimes: den SSH-Aufruf mit einem SHA und den öffentlichen Host-Schlüssel.
Das Secret `DEPLOY_KEY` liegt im Environment `production` des aufrufenden Repos.

Aufruf im App-Repo (auf einen Commit gepinnt, nicht `@main`):

```yaml
name: deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      sha:
        description: "Commit zum (Zurück-)Rollen, leer = aktueller Stand"
        required: false
concurrency: deploy
jobs:
  deploy:
    uses: elmohuppi-stack/deploy-workflow/.github/workflows/deploy.yml@<commit-sha>
    with:
      sha: ${{ inputs.sha || github.sha }}
      public_url: https://<app>.elmarhepp.de/
    secrets:
      DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
```

Entwurf und Sicherheitsmodell: `platform/AUSBAU-NACH-UMZUG.md`, Abschnitte 3a, 5, 6.
