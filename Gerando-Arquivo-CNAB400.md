1. Crie um arquivo.php e faça o autoload do projeto Gerador.
Autoload:
`function my_autoloader($class) {
    include 'vendor/guilhermeladeia/gerador/' . $class . '.php';
}
spl_autoload_register('my_autoloader');`

***

2. Crie uma instancia da classe que ira gerar seu arquivo.
Exemplo:
`$instanciaCnab400 = new \Cnab400\Cnab400();`

***

3. Crie um array para seu arquivo, informando as posições e seus respectivos valores;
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

4. Passe o segmento criado como parâmetro para seu método set, utilizando sua instância.
Exemplo:
`$instanciaCnab400Bra->setHeaderArquivo($headerArquivo);`

***

5. Por último, chame o método gerar através da instancia criada, informando o Layout do Arquivo, Nome do Arquivo e caminho, se necessário.
Exemplo:
`$instanciaCnab400Bra->gerar("Bradesco/Itau", "arquivoBradesco.txt");`

***

6. Execute o arquivo e o arquivo será gerado.