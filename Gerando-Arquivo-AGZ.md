1. Crie um arquivo.php e faça o autoload do projeto Gerador.
Autoload:
`function my_autoloader($class) {
    include 'vendor/guilhermeladeia/gerador/' . $class . '.php';
}
spl_autoload_register('my_autoloader');`

***

2. Crie uma instância da classe que irá gerar seu arquivo.
Exemplo:
`$instanciaAgz = new Agz\Agz();`

***

3. Crie um array para cada parte do seu arquivo, informando as posições e seus respectivos valores.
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

4. Passe o segmento criado como parâmetro para seu método set, utilizando sua instância.
Exemplo:
`$instanciaAgz->setSegmentoA($segmentoA);`

***

5. Por último, chame o método gerar através da instância criada, informando o Layout do Arquivo, Nome do Arquivo e caminho, se necessário.
Exemplo:
`$instanciaAgz->gerar("Agz02", "arquivoAgz02.txt", "C:\xampp\htdocs");

***

6. Execute o arquivo.php e o arquivo será gerado.

***

OBS: Informações repetidas não precisam ser informadas novamente.