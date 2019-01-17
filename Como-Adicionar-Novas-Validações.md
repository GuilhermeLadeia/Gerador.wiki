1. Abra o arquivoValidacao.php.

***

2. Crie um método com o nome da validação desejada. Exemplo: `public function validaCodigo($opcao, $posicao) {
    }`

***

3. Crie um array com as opções que a posição aceita. Exemplo: `$opcoes = [0, 1, 2];`

***

4. Crie uma condição if, em que haverá a função array_search. Exemplo: `if (array_search($opcao, $opcoes) === false) {
            throw new \Exception("Posição " . $posicao . " inválida");
        }`

***

5. Caso a opção digitada não esteja no array o programa dispara um erro.