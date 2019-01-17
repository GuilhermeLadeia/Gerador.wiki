Preencha as posições com seus respectivos valores nos arrays Header Arquivo, Tipo 1, 2, 3, entre outros, que se encontram no documento index.php, e depois execute-o.
1. Crie uma instancia da classe que ira gerar seu arquivo.
Exemplo:
`$instanciaCnab400Bra = new \Cnab400\Cnab400();`

***

2. Crie um array para seu arquivo, informando as posições e seus respectivos valores;
Exemplo:
`$headerArquivo = [1 => null,
        2 => 0001,
        3 => 1,
        4 => "",
        5 => 01,
        6 => "",
        7 => 040,
        8 => "",
        9 => 1,
        10 => 234654976,
    ];`
***

3. Passe o segmento criado como parâmetro para seu método set, utilizando sua instância.
Exemplo:
`$instanciaCnab400Bra->setHeaderArquivo($headerArquivo);`

***

4. Por último, chame o método gerar através da instancia criada, informando o Layout do Arquivo, Nome do Arquivo e caminho, se necessário.
Exemplo:
`$instanciaCnab400Bra->gerar("Bradesco", "arquivoBradesco.txt");`