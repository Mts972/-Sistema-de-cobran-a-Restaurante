# -Sistema-de-cobran-a-Restaurante
o programa irá analisar se vc possui saldo com o restaurante e passar para vc quando acabar o saldo ou quando vc terminar de pedir sem ter ter saldo
em portugol 
algoritmo "restaurante cobrança"

var
  
  saldo: inteiro
  frango: inteiro
  resposta: caracter
  conta: inteiro
  f: caracter
  conta1: inteiro


inicio
 frango <- 10 

 escreval ("Você possui saldo com o restaurante (responda sim ou não, e os voucher são apenas numeros terminados em 0 ):")
 leia (resposta)

 escolha (resposta)

 caso "sim"
 escreval ("digite seu saldo: ")
 leia(saldo)

 escreval ("você deseja realizar o pedido agora ? (responda com sim ou não)")
 leia(f)
 
 enquanto saldo > conta e f = "sim" faca
 escreval ("deseja nosso frango ?")
 leia (f)
 se (f = "sim") entao
 conta <- conta + frango
 fimse
 
 fimenquanto
 saldo <- saldo - conta
 conta <- saldo - conta

 escreval ("seu saldo atual é: ", saldo)
 escreval ("deseja continuar seu pedido?")
 leia(f)

 enquanto f = "sim" faca
 escreval ("deseja nosso frango ?")
 leia (f)
 se (f = "sim") entao

 conta1 <-  conta1 + frango 
 senao 

 escreval("obg pela preferência sua conta é: ", conta1 )
 fimse
 fimenquanto

 caso "não"
 escreval ("deseja realizar seu pedido ? (responda com sim ou não)")
 leia (f)
 
 enquanto f = "sim" faca

 escreval("deseja nosso frango ? (responda com sim ou não) ")
 leia (f)

 se ( f = "sim") entao
 conta <- conta + frango

 senao 
  escreval ("sua conta deu: ", conta)
  escreval ("obg pela preferência")
 fimse
 fimenquanto


 fimescolha
fimalgoritmo
