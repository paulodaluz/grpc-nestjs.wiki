Para usar deste modo você deverá realizar os seguintes passos:

- Startar o **user-backend-server**.
```bash
cd  .\user-backend-server\
npm run start:dev
```

- No insomnia criar uma nova request com o método **gRPC**.

![image](https://user-images.githubusercontent.com/47355769/158907229-cffa61f1-fb06-4d19-af7d-f19d5ac2752f.png)

- Selecione o arquivo user.proto dentro de grpc-nestjs/user-backend-server/src/proto/user.proto.

- Adicione a porta em que o gRPC está monitorando (setada no arquivo main.ts do server), que no nosso caso é ``localhost:50051``.

- Mande no body o seguinte objeto:
```
{"id": "bf65986e-7946-456c-bc98-c7dedeca71f6"}
```

- Basta realizar a request que irá retornar sucesso!

![image](https://user-images.githubusercontent.com/47355769/158907570-e572dbfe-8c24-49ed-84d4-77599915ba77.png)


**Lembrando que as informações são mockadas pois o intuito do projeto é aprender a respeito da implementação do gRPC.**

