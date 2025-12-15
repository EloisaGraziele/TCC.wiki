##  Clonar e rodar o projeto

Primeiro faça o clone do projeto:
```
git clone https://github.com/EloisaGraziele/TCC.git
```

Entre na pasta para acessá-lo. No terminal digite:
```
cd TCC
```

Copie o arquivo de exemplo de configuração e crie o arquivo .env com suas variáveis de ambiente:

```
cp .env.example .env
```
É preciso criar uma chave única de segurança para criptografia e sessões do Laravel. Para gerar essa chave de aplicação digite:

```
./vendor/bin/sail artisan key:generate
```
Suba os containers do Docker:

```
./vendor/bin/sail up -d
```
Instale as dependências do PHP:

```
./vendor/bin/sail composer install
```
Instale as dependências do Node.js:

```
./vendor/bin/sail npm install
```
Faça a execução das migrações do banco:

```
./vendor/bin/sail artisan migrate
```
Para processar e otimizar os arquivos CSS/JavaScript. Compile os assets:
```
./vendor/bin/sail npm run build
```
Para iniciar o sistema _web_, digite no seu navegador de internet:

```
http://localhost:8080
```
Para mais informações de como usar o sistema, clique [aqui](https://github.com/EloisaGraziele/TCC/wiki/Como-usar).






