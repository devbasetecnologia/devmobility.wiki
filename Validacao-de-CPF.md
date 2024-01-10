## Orientações sobre a Validação de CPF   

- Valida CPF = que apenas validará se o cpf é válido (e nada mais).  

- Valida Nome (que precisa estar com a opção "valida cpf" ativada para funcionar) = VALIDARÁ O NOME (além do cpf).  
Lembrando que NÃO é obrigatório usar o "Valida Nome" se for utilizar a Validação de CPF.  
Resumo do funcionamento: Ignora o assento, elimina pontos, precisa coincindir o primeiro nome, e pelo menos um dos nomes seguintes (segundo nome, ou sobrenome).  

- Exemplos:  
José Oliveira = Jose Oliveira  
José Carlos Oliveira = Jose Carlos Oliveira  
José C Oliveira = Jose Oliveira  
José C. Oliveira = Jose C Oliveira  

**Essas 4 opções seriam aceitas pela validação de nome.**

- Já essa provavelmente seria recusado:
José C.Oliveira = pois seria considerado "Jose COliveira"