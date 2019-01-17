1. Crie um arquivo.php e faça o autoload do projeto Gerador.
Autoload:
`function my_autoloader($class) {
    include 'vendor/guilhermeladeia/gerador/' . $class . '.php';
}
spl_autoload_register('my_autoloader');`

***

2. Crie uma instancia da classe que ira gerar seu arquivo.
Exemplo:
`$instanciaCnab240 = new \Cnab240\Cnab240();`

***

3. Crie um array para seu arquivo, informando as posições e seus respectivos valores;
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

4. Passe o segmento criado como parâmetro para seu método set, utilizando sua instância.
Exemplo:
`$instanciaCnab240->setHeaderArquivo($headerArquivo);`

***

5. Por último, chame o método gerar através da instancia criada, informando o Layout do Arquivo, Nome do Arquivo e caminho, se necessário.
Exemplo:
`$instanciaCnab240->gerar("Sicoob081", "arquivoSicoob081.txt");`

*** 

6. Execute seu arquivo.php e o arquivo será gerado.

***

OBS: Informações repetidas não precisam ser informadas novamente.