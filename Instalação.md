1 - Certifique-se que você está com o Docker instalado na sua máquina

https://docs.docker.com/engine/install/

2 - Baixe o projeto na sua máquina

`git clone git@github.com:EvertonHilario/dinheiro-ou-cartao.git`

3 - Renomeie o arquivo .env-example para .env e atribua os valore às variáveis de ambiente

4 - Acesse a pasta docker/ e execute o script installer.sh

`sh installer.sh`

Observação: ao executar este script possivelmente irá dar erro pois um dos comandos executam as migrations porém, não dá tempo do MySql ser inicializado, para resolver isso, basta rodar novamente o script.

Comando executados no script  installer.sh:
* docker-compose up -d
* docker exec dinheiro-ou-cartao composer install
* docker exec dinheiro-ou-cartao php artisan migrate
* docker exec dinheiro-ou-cartao php artisan db:seed --class=estrutura_apresentacao
* docker exec dinheiro-ou-cartao vendor/bin/phpunit tests/Unit/
* docker exec dinheiro-ou-cartao vendor/bin/phpunit tests/Integration/
* docker exec dinheiro-ou-cartao php artisan queue:listen

5 - Criar a Queue no RabbitMk

![](https://camo.githubusercontent.com/ceb500d96f59dd1938b551630834374b4eab9eeac8f3a6c5d5b5e8f9521232e5/68747470733a2f2f6c68362e676f6f676c6575736572636f6e74656e742e636f6d2f5a76514479596f6a65396b36586b525838315737646a355a624e4f44375f5244477a5f4732495a686559645f6e4d6c55775f4462636d6c2d48304b6b574d6538747369535550534b762d715270683063777759313d77313834382d68393739)

Depois de cadastrada a Queue deve ser setada no .env 
