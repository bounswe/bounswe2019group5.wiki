# Requirements
* Docker
* Docker compose

# Deployment
1. Clone repo
2. Switch branch to backend
3. Go to related directory 
4. Up server with db
```bash
git clone https://github.com/bounswe/bounswe2019group5.git
git checkout origin/backend
cd bounswe2019group5/backend
docker-compose up -d  --build
```

# Database Script
```bash
docker exec backend_db_1 pg_restore -d postgres -v db_dump/bonibon.tar
```