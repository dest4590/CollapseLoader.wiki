1. Clone the CollapseWeb repository: 
```
git clone https://github.com/dest4590/CollapseWeb
```
2. Edit `docker-compose.yml` with your preferred editor:
 
  Change the ADMIN_USERNAME, ADMIN_PASSWORD, and ADMIN_EMAIL with your credentials.
 
  Edit the port by changing the first value in the file:
```yaml
    ports:
      - 8001:8000
```

3. Build the container image with: 
```
docker compose build
```

4. Run the container with:
```
docker compose up -d
```