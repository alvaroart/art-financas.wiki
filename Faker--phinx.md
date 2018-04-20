utilizamos o $faker->unique para garantir que não existem usuários com email repetidos, em nossa geração de usuários teste.

A lógica de criação de usuários teste é muito parecida com a criação de categorias, porém com campos diferentes e uma particularidade nos emails, que não podem ser repetidos.

Depois de criarem estes arquivos e configurações, basta rodarmos as migrations e as seeds, novamente. Vejam os comandos abaixo:

vendor\bin\phinx.bat migrate ou vendor\bin\phinx migrate

vendor\bin\phinx.bat seed:run ou vendor\bin\phinx seed:run