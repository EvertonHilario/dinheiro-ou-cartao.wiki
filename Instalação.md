1 - Certifique-se que você está com o Docker instalado na sua máquina

https://docs.docker.com/engine/install/

2 - Baixe o projeto na sua máquina

git clone git@github.com:EvertonHilario/dinheiro-ou-cartao.git

3 - Renomeie o arquivo .env-example para .env e atribua os valore às variáveis de ambiente

4 - Acesse a pasta docker/ e execute o script installer.sh

sh installer.sh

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

![](https://lh6.googleusercontent.com/ZvQDyYoje9k6XkRX81W7dj5ZbNOD7_RDGz_G2IZheYd_nMlUw_Dbcml-H0KkWMe8tsiSUPSKv-qRph0cwwY1=w1848-h979)

Depois de cadastrada a Queue deve ser setada no .env 
