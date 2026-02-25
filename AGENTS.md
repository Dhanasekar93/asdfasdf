## Cursor Cloud specific instructions

### Project overview

Single-file Bash utility (`mongo-script.sh`) that runs MongoDB queries interactively and formats results as ASCII tables.

### System dependencies

- **MongoDB 7.0** (server `mongod` + shell `mongosh`) — installed from the official MongoDB apt repo for Ubuntu Jammy.
- **`mongo` symlink** — the script uses the legacy `mongo` command; a symlink at `/usr/local/bin/mongo -> /usr/bin/mongosh` provides compatibility.
- **`jq`** and **`column`** (from `util-linux`) — pre-installed in the base image.

### Starting MongoDB

```bash
mkdir -p /data/db /var/log/mongodb
mongod --dbpath /data/db --logpath /var/log/mongodb/mongod.log --fork
```

Verify with: `mongosh --eval "db.runCommand({ping:1})" --quiet`

### Running the script

The script is interactive — it prompts for a MongoDB URI and a query via stdin.

**Non-interactive usage** (pipe inputs):
```bash
printf 'mongodb://localhost:27017/testdb\ndb.users.find({})\n\n' | bash mongo-script.sh --column-header 3
```

- The `--column-header N` flag limits the number of displayed columns.
- Press Enter on an empty line (or send a blank line) to execute the query.

### Known caveats

- There are no automated tests, linter configs, or build steps in this repository.
