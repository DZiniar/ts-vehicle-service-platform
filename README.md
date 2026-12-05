## Vehicle-microservice:
### Для запуску на локалці:
На локалці створіть `.env` з прикладу та запустіть:
````
git clone https://github.com/DZiniar/ts-vehicle-service-platform
cd ts-vehicle-service-platform
cp .env.example .env
docker-compose build --no-cache
docker-compose up
````
 - `http://localhost:3000` - публічний фронтенд
 - `http://localhost:3001` -  публічний user-service
 - `http://localhost:3002` - публічний vehicle-service
 - `http://localhost:15672` - публічний dashboard RMQ

### На сервері:
Майже все ідентично, проте не забудьте створити `.env` зі своїми значеннями (`cp .env.example .env`).
````
git clone https://github.com/DZiniar/ts-vehicle-service-platform
cd ts-vehicle-service-platform
cp .env.example .env
docker-compose build --no-cache
docker-compose up
````
