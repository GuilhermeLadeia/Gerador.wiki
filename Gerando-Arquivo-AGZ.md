Preencha as posições com seus respectivos valores nos arrays do segmento A, G e Z, os quais se encontram no documento index.php, e depois execute-o.
1. Crie uma instância da classe que irá gerar seu arquivo.
Exemplo:
`$instanciaAgz = new Agz\Agz();`

***

2. Crie um array para cada parte do seu arquivo, informando as posições e seus respectivos valores.
Exemplo:
`$segmentoA = [1 => "",
        2 => 20,
        3 => "66775849384",
        4 => "CenterSis",
        5 => 789,
        6 => "Sicoob",
        7 => null,
        8 => 234567,
        9 => 02,
        10 => "Futuro",
    ];`

***

3. Passe o segmento criado como parâmetro para seu método set, utilizando sua instância.
Exemplo:
`$instanciaAgz->setSegmentoA($segmentoA);`

***

4. Por último, chame o método gerar através da instância criada, informando o Layout do Arquivo, Nome do Arquivo e caminho, se necessário.
Exemplo:
`$instanciaAgz->gerar("Agz02", "arquivoAgz02.txt", "C:\xampp\htdocs");

