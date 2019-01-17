1. Crie uma classe php dentro da pasta Layout.

***

2. Crie os métodos de acordo com seus seguimentos. Esses métodos devem retornar um array multidimensional, o qual deve haver as posições, e em cada posição um array contendo o tamanho e o tipo e informação que aquela posição espera. Exemplo:
`public function segmentoG() {
        return [
            1 => [1, 'texto'],
            2 => [20, 'texto'],
            3 => [8, 'texto'],
            4 => [8, 'texto'],
            5 => [44, 'texto'],
            6 => [12, 'num'],
            7 => [7, 'num'],
            8 => [8, 'num'],
            9 => [8, 'texto'],
            10 => [1, 'num'],
            11 => [23, 'texto'],
            12 => [1, 'num'],
            13 => [9, 'texto'],
        ];
    }`

***
 
3. Deve haver também um método Default de cada seguimento, onde o usuário deve atribuir valores fixos a determinadas posições e não precisam ser informados no index. Exemplo: `public function segmentoGDefault1(){
        return [
            1 => "G",
            9 => 3,
            11 => "",
            13 => "",
        ];
    }`

***

4. Além disso, deve haver um método Dinamico de cada seguimento, onde o usuário deve atribuir valores que não precisam ser informados no index e são calculados pelo programa. Exemplo: `public function segmentoZDinamico($contaLinhas, $somaValor) {
        return[
            2 => $contaLinhas,
            3 => $somaValor,
        ];
    }`

***

5. Por ultimo, deve haver um método Validação de cada seguimento, onde o usuário deve atribuir validações às posições que ele deseja validar. Exemplo:`public function segmentoGValidacao() {
        return [
            5 => "validaCodigoBarra",
            10 => "validaFormaArrecadacao",
            12 => "validaFormaPagamento"
        ];
    }`