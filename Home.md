Welcome to the weblab-scripts wiki!


# Publicação de projetos no servidor weblab.nees.com.br

Os seguintes três passos são necessários:
 - (0) Criar um fork do projeto GitHub
 - (1) Preparar o código para ser executado no servidor NEES
 - (2) Acessar no servidor NEES
 - (3) Instalar sua aplicação no servidor NEES

## (0) Criar um fork do projeto GitHub

Veja-se: https://docs.github.com/pt/get-started/quickstart/fork-a-repo

A base do fork deve ser solicitado ao orientador

## (1) Preparar o código para ser executado no servidor NEES

### Mudar a porta `8080` proxy de sua aplicação para o proxy adequado

No arquivo `Server.js` (linhas ~ 49 - 50) 

```
app.listen(8080, 'localhost');
```

Deve-se mudar por:

```
app.listen([reverse proxy], 'localhost');
```

*Obs.*: A lista de proxies [reverse proxy] de cada aplicação foi enviada no grupo da disciplina, mas pode solicitar ela a qualquer momento no chat ou no email do professor geiser@alumni.usp.br

### Mudar a url no qual o serviço de requisição é assinado

No arquivo `webapp/scripts/services.js` (linhas ~ 106 - 107) 

```
webapp/scripts/services.js
    this.save = function() {
        $http({
            url: "http://localhost:8080/save-response",
            dataType: "json",
```


Deve-se mudar por:

```
webapp/scripts/services.js
    this.save = function() {
        $http({
            url: "https://weblab.nees.com.br/[username]/save-response",
            dataType: "json",
```

*Obs.*: A lista de usuários [user name] de cada aplicação foi enviada no grupo da disciplina, mas pode solicitar ela a qualquer momento no chat ou no email do professor geiser@alumni.usp.br

Atualize o código com as mudanças no seu github

```
git push
```


## (2) Acessar no servidor NEES

``` 
ssh -p 8225 [username]@proxy-academico.nees.com.br
```

*Obs.*:

- Para o primeiro acesso, a senha são os oito últimos dígitos do seu número de celular.
- Para usuário de windows, baixar algum cliente SSH (https://www.putty.org).

  - Nome do usuário: [username]
  - Host: proxy-academico.nees.com.br
  - Port: 8225


## (3) Instalar sua aplicação no servidor NEES

Todos os seguintes comandos devem ser executados no servidor NEES 

*Obs*: Se esta usando windows, os comandos seguintes devem ser executados no terminal do Putty (ou o terminal de qualquer cliente SSH)

### Baixar seu projeto do GitHub para o servidor NEES

```
git clone [url of your GitHub.com repository] [folder name] 
```

## Instalar as librarias e pacotes da aplicação

```
cd [folder name]
npm install 
```


## Executar sua aplicação 

A gente vai utilizar o gestor de aplicações PM2 para gerenciar sua aplicação.

Inicializar a aplicação 

```
pm2 start Server.js
```

> Para inicializar o aplicativo na nova versão do [gamification-workbench](https://github.com/geiser/gamification-workbench), primeiro compile o projeto com build e levante o servidor pm2 com os seguintes comandos:
>  ```
>  npm run build
>  pm2 start "npm run server" --name stApp
>  ```


A aplicação irá rodar no website: 

 - https://weblab.nees.com.br/[username]/


Parar a aplicação 

```
pm2 stop Server.js
```

> Na nova versão do [gamification-workbench](https://github.com/geiser/gamification-workbench), para parar a aplicação empregue:
> ```
> pm2 stop stApp
> ```


Listar o estado da aplicação 

```
pm2 status
```

Maior informação [https://pm2.keymetrics.io/docs/usage/quick-start/](https://pm2.keymetrics.io/docs/usage/quick-start/)

