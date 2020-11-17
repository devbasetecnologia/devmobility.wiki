O sistema disponibiliza uma validação feita por CPF no momento do cadastro (contratado através de empresas tercerias). 
Porém, além desse validação no cadastrado, também é possível utilizar o **"Antifraude"**.

O sistema "Antifraude" trata-se de uma verificação mais severa. 
Nesse tipo de validação antifraude, é consultada mais informações que a validação por CPF faz no momento do cadastro. Essas informações são consultadas no momento em que um cliente realiza o cadastro do cartão de crédito, e são consultados os: dados do cartão, data de aniversário, nome da mãe.

Lembrando que trata-se de uma função opcional.
- Para realizar essa verificação é necessário contratar o pacote "C" na empresa CPF.CNPJ.   
O valor é R$ 0,17 centavos por consulta.

- Ou se preferir, pode fazer uma contratação diretamente com a DevBase. Nesse caso, utilizamos os serviços da empresa "NewDbase".   
O valor também é R$ 0,17 centavos por consulta.
E vc pode escolher entre uma validação "média" ou "Severa".

A diferença entre a validação "média" e a "severa", é apenas no funcionamento, pois o valor é o mesmo pela NewDbase.
E é possível alterar o tipo validação sempre que desejar, pela tela de "Configurações > Sistema".

- A **"Validação Média"**, permite que uma pessoa utilize o cartão de outra, desde que ela tenha todos os dados necessários do cartão do dono, (dados do cartão, data nascimento, nome da mãe)

- A **"Validação Severa"**, somente o dono do cartão conseguirá utilizar o cartão. Ou seja, os dados do cadastro, precisam ser exatamente conforme os dados que forem validados com a consulta realizada no Antifraude.
 
