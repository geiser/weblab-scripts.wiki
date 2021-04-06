Welcome to the weblab-scripts wiki!


# Publicação de projetos no servidor weblab.nees.com.br

## Acesso na plataforma

``` 
ssh -p 8225 [username]@proxy-academico.nees.com.br
```

*Obs.*:

- Para o primeiro acesso, a senha são os oito últimos dígitos do seu número de celular.
- Usuário windows para acesso na plataforma precisam baixar algum cliente SSH (https://www.putty.org).

  - Nome do usuário: [username]
  - Host: proxy-academico.nees.com.br
  - Port: 8225

## Baixar seu projeto do GitHub para o servidor NEES

```
git clone [url of your GitHub.com repository] [folder name] 
```


## Instalar as librarias e pacotes da aplicação

```
cd [folder name]
npm install 
```

## Mudar a porta `8080` proxy de sua aplicação para o proxy adequado

No arquivo `Server.js` (linhas ~ 49 - 50) 

```
app.listen(8080, 'localhost');
```

Deve-se mudar por:

```
app.listen([reverse proxy], 'localhost');
```

*Obs.*: A lista de proxies [reverse proxy] de cada aplicação foi enviada no grupo da disciplina, mas pode solicitar ela a qualquer momento no chat ou no email do professor geiser@alumni.usp.br

## Mudar a url no qual o serviço de requisição é assinado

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
            url: "hhttps://weblab.nees.com.br/[user name]/save-response",
            dataType: "json",
```

*Obs.*: A lista de usuários [user name] de cada aplicação foi enviada no grupo da disciplina, mas pode solicitar ela a qualquer momento no chat ou no email do professor geiser@alumni.usp.br


## Executar sua aplicação 

A gente vai utilizar o gestor de aplicações PM2 para gerenciar sua aplicação.

Inicializar a aplicação 

```
pm2 start Server.js
```

A aplicação irá rodar no website: 

 - https://weblab.nees.com.br/[username]


Parar a aplicação 

```
pm2 stop Server.js
```

Listar o estado da aplicação 

```
pm2 status
```

Maior informação [https://pm2.keymetrics.io/docs/usage/quick-start/](https://pm2.keymetrics.io/docs/usage/quick-start/)

