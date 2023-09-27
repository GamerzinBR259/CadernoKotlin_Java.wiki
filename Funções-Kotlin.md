### //Criação da minha função olamundo()

> Esta é uma função que não aceita nenhum parâmetro e imprime "olá Mundo" quando chamada.


`>fun olaMundo(){`

`println("Olá Mundo")`

`}`

***

### //Função passando parâmetros

> Esta função aceita um parâmetro "nome" do tipo String e imprime uma saudação com o nome fornecido.


`fun bemV(nome: String) {`

 `println("Bem Vindo " + nome)`

`}`

***
### //Função com vários parâmetros

> Esta função aceita dois parâmetros, nome do tipo String e idade do tipo Int, e imprime uma mensagem contendo o nome e a idade

`fun idade(nome: String, idade: Int){`

  `println(nome + " tem " + idade + `

 `" anos")`

`}`

`fun soma(n1:Int, n2:Int){`

  `println(n1 + n2)`

`}`

***

### //Passando 

`fun incremento(x: Int): Int {`

  `return (x + 1)`

`}`

***

### //Soma com retorno

`fun soma2(Num1:Int, Num2: Int): Int {`

  `return (Num1 + Num2)`

`}`

***

### //Divide() dois números reais

`fun Divide(Numero1:Double, Numero2:Double): Double {`

  `return (Numero1 / Numero2)`
`}`

***

### //Aqui a função principal do programa Kotlin

`fun main (){`

  `olaMundo()`

  `olaMundo()`

  `olaMundo()`

***

###   //Chamar bemV() com parâmetro

`  bemV("Victor")`

***

 ###  //Chamar a função idade()

`  idade("Victor", 17)`

***

  ### //Chamar função soma()

 ` soma(2,2)`

  `soma(5,7)`

***

 ###  //Criar variável para armazenar o retorno

 ` var resultado=incremento(40)`

  `println(resultado)`

***

  ### //Soma com retorno

 ` var result=soma2(20,30);`

  `println(result)`

***

###   //Divide com retorno

 ` var dividoresultado=Divide(100.0,2.0)`

`}`

Link Funcional: https://replit.com/@GamerzinBR259/Funcoes#main.kt