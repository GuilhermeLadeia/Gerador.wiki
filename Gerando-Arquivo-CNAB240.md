![](https://prnt.sc/lxhbuj)Preencha as posições com seus respectivos valores nos arrays Header Arquivo, Header Lote, entre outros, que se encontram no documento index.php, e depois execute-o.
1. Crie uma instancia da classe que ira gerar seu arquivo.
Exemplo:
`$instanciaCnab240 = new \Cnab240\Cnab240();`

2. Crie um array para seu arquivo, informando as posições e seus respectivos valores;
Exemplo:
`$headerArquivo = [1 => 756,`
        `2 => 0,`
        `3 => 0,`
        `4 => "",`
        `5 => 1,`
        `6 => 4848725160,`
        `7 => "",`
        `8 => 5678,`
        `9 => "1",`
        `10 => 234654976213,`
        `11 => 9,`
        `12 => "a",`
        `13 => "áõê!+@",`
        `14 => "SICOOB",`
        `15 => "",`
        `16 => 1,`
        `17 => 20181130,`
        `18 => 141020,`
        `19 => 234567,`
        `20 => 81,`
        `21 => 00000,`
        `22 => "",`
        `23 => "",`
        `24 => "",`
    `];`

3. Passe o segmento criado como parâmetro para seu método set, utilizando sua instância.
Exemplo:
`$instanciaCnab240->setHeaderArquivo($headerArquivo);`

4. Por último, chame o método gerar através da instancia criada, informando o Layout do Arquivo, Nome do Arquivo e caminho, se necessário.
Exemplo:
`$instanciaCnab240->gerar("Sicoob081", "arquivoSicoob081.txt");`