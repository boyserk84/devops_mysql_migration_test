# DevOps: MySQL Migration Local Test

Using `Docker` container to launch MySQL instance locally for verifying the `sql` can be migrated successfully to a newer version prior to the actual migration.

## Prerequisites
- Docker `4.48.0` or higher
- `MySQL` database file (e.g. `sql`)

## How to get the docker up
1. Go to the directory where the docker-compose.yml is located
```
cd docker
```

2. Run the following command to get Docker image up
```
docker-compose up
```

3. Launch `adminer`
```
http://localhost:8080
```

4. Enter `root` password and click `login`

## How to backup the existing database

Run the following command:
```
mysqldump -u [USERNAME] -p [DATABASE_NAME] > [BACKUP_FILENAME].sql
```

## How to migrate sql to ensure compatibility
e.g. Verify if `MySQL 4` can be migrated to `MYSQL 8`

1. Backup the existing database and export to `sql` file

2. Get `MySQL` Docker containers up running

3. Go to `http://localhost:8080` to access database through `Adminer` 

4. After login, click `import`

5. Follow the instruction to upload `sql` file, click `execute`

6. Check if there is any error

## Clean up Docker container
Run the following command to clean up the existing volume
```
docker-compose down -v
```