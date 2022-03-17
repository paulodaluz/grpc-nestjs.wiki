Para usar deste modo você deverá realizar os seguintes passos:

- Startar o **user-backend-server**.
```bash
cd  .\user-backend-server\
npm run start:dev
```

- Startar o **products-backend-client**.
```bash
cd .\products-backend-client\
npm run start:dev
```

- No insomnia importar o seguinte CURL:
```
curl --request GET \
  --url http://localhost:3001/products/bf65986e-7946-456c-bc98-c7dedeca71f6
```
Esse curl serve para batermos na rota do MS Products, onde nesta rota irá ser realizado uma request via gRPC para o MS User, pegar o CPF e retornar os dados dos produtos.


- Basta realizar a request que irá retornar sucesso!

![image](https://user-images.githubusercontent.com/47355769/158908225-b4a17554-2c74-4f1d-b13d-161c231fc237.png)


**Lembrando que as informações são mockadas pois o intuito do projeto é aprender a respeito da implementação do gRPC.**

