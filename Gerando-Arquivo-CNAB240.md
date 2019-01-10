![](https://prnt.sc/lxhbuj)Preencha as posições com seus respectivos valores nos arrays Header Arquivo, Header Lote, entre outros, que se encontram no documento index.php, e depois execute-o.
1. Crie uma instancia da classe que ira gerar seu arquivo.
Exemplo:
`$instanciaCnab240 = new \Cnab240\Cnab240();`

***

2. Crie um array para seu arquivo, informando as posições e seus respectivos valores;
Exemplo:
`$headerLote = [1 => null,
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
`$instanciaCnab240->setHeaderArquivo($headerArquivo);`

***

4. Por último, chame o método gerar através da instancia criada, informando o Layout do Arquivo, Nome do Arquivo e caminho, se necessário.
Exemplo:
`$instanciaCnab240->gerar("Sicoob081", "arquivoSicoob081.txt");`

*** 

Opcional: preencha com `null` as informações repetidas(apenas no Header Arquivo coloque o valor).
- Código do banco;
- Número de inscrição da empresa;
- Agência;
- Conta;