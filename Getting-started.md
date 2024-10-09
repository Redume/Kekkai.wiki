## Docker
1. Install Docker compose
2. Clone the project repository
```bash
git clone https://github.com/Redume/Kekkai
```
3. Go to the directory
```bash
cd Kekkai
```
4. Edit config files (`config_sample.yaml` & `.env-sample`). More information about each value is written [here](https://github.com/Redume/Kekkai/wiki/Config)
5. After editing, rename the config files by removing `-sample` in the name
6. Launch Docker Compose
```
docker compose -f "docker-compose.yaml" up -d --build
```