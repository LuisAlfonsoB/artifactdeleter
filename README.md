Workflow do delete all your github account artifacts
Setup steps:

Create a PAT at GitHub → Settings → Developer settings → Personal access tokens. Give it repo and workflow scopes (classic token), or fine-grained access with Actions read/write on the target repos.
In the repo that will host the workflow, go to Settings → Secrets and variables → Actions and add a secret named GH_PAT with the token.
Then go to the Actions tab, pick the workflow, and click "Run workflow."

Be careful with the all-repos version: it deletes artifacts in every repo you own, and deletion is permanent.
