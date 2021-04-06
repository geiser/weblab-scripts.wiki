Welcome to the weblab-scripts wiki!


# Publicação de projetos no servidor weblab.nees.com.br

## Acesso na plataforma

``` 
ssh -p 8225 [username]@proxy-academico.nees.com.br
```

*Obs.*:

- Para o primeiro acesso, a senha são os oito últimos dígitos do seu número de celular.
- Usuário windows para acesso na plataforma precisam baixar algum cliente SSH (https://www.putty.org).

## Copiar seu projeto do GitHub para a plataforma

```
git clone [url of your GitHub.com repository] [folder name] 
cd [folder name]
```

## Mudar a porta `8080` proxy de sua aplicação

Arquivo `Server.js` (linhas ~ 49 - 50) 

```
app.listen(8080, 'localhost');
```

Arquivo `webapp/scripts/services.js` (linhas ~ 106 - 107) 

```
webapp/scripts/services.js
    this.save = function() {
        $http({
            url: "http://localhost:8080/save-response",
            dataType: "json",
```

*Obs.*: A lista de proxies de cada aplicação será enviada por privado.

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
pm2 monit
```

Maior informação [https://pm2.keymetrics.io/docs/usage/quick-start/](https://pm2.keymetrics.io/docs/usage/quick-start/)

