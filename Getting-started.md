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

## Manual

1. Install [Node.JS][node-js] v20 & [PostgreSQL v15][postgresql] & [Python v13.3][python]
2. Clone the project repository
```bash
git clone https://github.com/Redume/Kekkai
```
3. Go to the directory
```bash
cd Kekkai
```
4. Install library.
In `/shared/logger`, `/shared/config`, `/shared/database`, `/collect-currency`, `/server`, the required node.JS libraries
In each of the directories, you need to write this command
```bash
npm install
```
4.1 Install python libraries
```bash 
pip3 install -r chart/requirements.txt 
```
5. Launch services.
There are all three services `MainService`, `Collect-currency`, `Chart`
- `MainService` is an API for getting the exchange rate
```bash
cd /server & node .
```
- `Collect-Currency` is a service for collecting  and save the rate in a database
```bash
cd collect-currency/src/ && node .
```
- `ChartService` is a service for creating currency rate charts
```bash
python3 main.py
```

[node-js]: https://nodejs.org/en/download/package-manager/
[postgresql]: https://www.postgresql.org/download/
[python]: https://www.python.org/