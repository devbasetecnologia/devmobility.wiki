
---
Através do menu **Financeiro > Configurar Acertos**, é possível acessar a tela que configura em quais dias o acerto pós pago será cobrado, e qual o limite negativo para o acerto pré pago.

![image](https://user-images.githubusercontent.com/73498763/142666380-f322fcf6-5b56-4393-85d3-b8fd523674c9.png)


1- **Dia Acerto Semanal:** Dia da semana em que os prestadores **pós pagos** que tiverem com opção **Semanal** configurada na **Periodicidade** devem ser cobrados. O dia da semana deverá ser informado. Ex: 1 Domingo, 2 Segunda, 3 Terça, 4 Quarta, 5 Quinta, 6 Sexta e 7 Sábado.

2- **Acerto Primeira Quinzena:** Dia em que os prestadores **pós pagos** que tiverem com opção **Quinzenal** configurada na **Periodicidade** - devem ser cobrados na primeira metade do mês. 

3- **Acerto Segunda Quinzena:** Dia em que os prestadores **pós pagos** que tiverem com opção **Quinzenal** configurada na **Periodicidade** - devem ser cobrados na segunda metade do mês. 

4- **Dia Acerto Mensal:** Dia em que os prestadores pós pagos que estiverem com opção **Mensal** configurada na **Periodicidade** devem ser cobrados

5- **Dias Verificação Pagamento:** (legado - sem utilidade).

6- **Limite Negativo:** Limite que o saldo do prestador que estiver configurado como **Pré Pagos** pode ficar negativado até que ele pare de receber chamadas em que o valor fique em **posse do prestador**.

- **Exemplo:** Se o limite configurado estiver em **-50,00**, e o saldo do prestador for **-R$35,00**, ele ainda continuará recebendo chamadas no dinheiro, quando passar deste limite, ele receberá apenas chamadas que o pagamento fique em **posse da plataforma** como as chamadas de **cartão de crédito** ou **saldo**.

7- **Pós Pago - Tolerância Negativo:** A tolerância negativa faz com que se o prestador esteja devendo um valor que esteja entre a tolerância e zero tenha seu pagamento postergado para a próxima data de vencimento e não fique inadimplente. Este campo também pode ser usado como filtro na tela [**Prestadores > Financeiro Prestadores**](https://github.com/devbasetecnologia/devmobility/wiki/Financeiro-Prestadores) para filtrar os prestadores que tem o valor a pagar abaixo desta tolerância.

8- **Pós Pago - Tolerância Positivo:** Este campo pode ser usado como filtro na tela [**Prestadores > Financeiro Prestadores**](https://github.com/devbasetecnologia/devmobility/wiki/Financeiro-Prestadores) para filtrar os prestadores que tem o valor a pagar a cima desta tolerância.



9- **Vencimento Dias Depois Deixar Para Próximo:** Quantidade de dias que o prestador terá seu pagamento com vencimento para o próximo período quando acaba de ser cadastrado. 

- **Exemplo:** O prestador foi cadastrado como **Pós Pago - Quinzenal** no dia 13, e o **Acerto Primeira Quinzena** é dia 15. Se o **Vencimento Dias Depois Deixar Para Próximo** for 3, ele terá seu acerto cobrado apenas na **Segunda Quinzena**


10- **Pós Pago - Dias Tolerância:** Permite que o prestador pague a quantidade de dias configurada após a data de vencimento. Por exemplo: Se um prestador tem vencimento mensal para dia 20, e o campo **Pós Pago - Dias Tolerância** estiver com um valor de 3, o prestador poderá pagar até o dia 24.


11- **Pré pago** valor mínimo para saque- Valor mínimo que o prestador pode sacar 


12- **Pós pago** mínimo para saque- valor mínimo que o prestador pode sacar 


