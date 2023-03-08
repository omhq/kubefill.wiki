* Clone the repo.
* Run the following in separate terminals in order:

```bash
# start the postgres db
docker compose up kubefill-postgres

# start the repo server
BINARY_NAME=kubefill-reposerver REPO_ROOT=/path/to/repo/repos SSH_ROOT=/path/to/repo/ssh go run .

# start the web server
BINARY_NAME=kubefill-server KUBEFILL_POSTGRES=localhost KUBEFILL_SERVER_REPO_SERVER=localhost:8081 KUBECONFIG=~/.kube/config LOGS_PATH=/path/to/repo/logs SECRETS_KEY=04076d64bdb6fcf31706eea85ec98431 go run .

# start ui
cd ui && npm run start
```