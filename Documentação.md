# Gerador de Arquivos
O gerador de arquivos é um programa para a troca de informações entre sistemas, o qual gera um arquivo txt baseado nas posições e valores informados pelo usuário.

# Instalação

## Composer
Se você já conhece o Composer, simplesmente adicione a dependência abaixo à diretiva "require" seu composer.json:

`"guilhermeladeia/gerador":"dev-master"`

Após ter criado seu arquivo composer.json, basta acessar o terminal na pasta com o composer.json e digitar o comando `composer install` e o programa será instalado automaticamente.

# Modelos Disponíveis

* AGZ
* CNAB240

# Gerando Arquivo AGZ

Preencha as posições com seus respectivos valores nos arrays do segmento A, G e Z, os quais se encontram no documento index.php, e depois execute-o.

# Gerando Arquivo CNAB240

Preencha as posições com seus respectivos valores nos arrays Header Arquivo, Header Lote, entre outros, que se encontram no documento index.php, e depois execute-o.

# Especificações
* Preencha os campos de valor com 2 casas decimais;
* Preencha as datas no formato: `YYYYMMDD`;
* Não é necessário preencher os campos string com todos os caracteres, pois será completado automaticamente com espaços à direita;
* Não é necessário preencher os campos numérico com todos os caracteres, pois será completado automaticamente com 0 à esquerda;

# Atualizações

Para atualizar basta acessar o terminal na pasta que se encontra o composer.json, digitar o comando `composer update` e o projeto será atualizado automaticamente.

# Licença

* MIT license