#### ``` docker network create alura```

####

``` docker run -d --rm --net alura --hostname rabbit1 --name rabbit1 -p 8085:15672 -e RABBITMQ_ERLANG_COOKIE=alura_secret rabbitmq:3.10-management```

####

``` docker run -d --rm --net alura --hostname rabbit2 --name rabbit2 -p 8086:15672 -e RABBITMQ_ERLANG_COOKIE=alura_secret rabbitmq:3.10-management```

####

``` docker run -d --rm --net alura --hostname rabbit3 --name rabbit3 -p 8087:15672 -e RABBITMQ_ERLANG_COOKIE=alura_secret rabbitmq:3.10-management```

# Docker

No terminal, para fazermos com que o rabbit2 se junte com o rabbit1, primeiro, executaremos o seguinte comando:

#### ```docker exec -it rabbit2 rabbitmqctl stop_app```

Isto é, paramos o rabbit2. Repare que apareceu uma mensagem informando que a variável de ambiente será removida em uma
versão futura, que devemos priorizar e usar o arquivo .erlang.cookie.
Em seguida, rodaremos o reset das configurações do rabbit2:

#### ```docker exec -it rabbit2 rabbitmqctl reset```

#### ``` docker exec -it rabbit2 rabbitmqctl join_cluster rabbit@rabbit1```

As outras colunas não foram exibidas, mas o rabbit@rabbit2
Consta como "Node not running" (em português, "o nó não está em execução"). O nome é somente o rabbit e o hostname que é
rabbit1, rabbit2 e rabbit3.
Com esses comandos, paramos, resetamos e quando fizemos o join cluster, ele já consta no RabbitMQ. A partir disso,
precisamos iniciar o nó usando o comando:

#### ```docker exec -it rabbit2 rabbitmqctl start_app```

#### ```docker exec -it rabbit3 rabbitmqctl stop_app```

#### ```docker exec -it rabbit3 rabbitmqctl join_cluster rabbit@rabbit1```

#### ```docker exec -it rabbit3 rabbitmqctl start_app```