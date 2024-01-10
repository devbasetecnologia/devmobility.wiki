## Orientações sobre a Validação de CPF   

- **"Valida CPF na Receita"** = que apenas validará se o CPF informado no momento do cadastro é válido (e nada mais).  

- **"Valida Nome"** (precisa estar com a opção "Valida CPF" ativada para funcionar) = VALIDARÁ, além do CPF, o NOME que foi informado no momento do cadastro.  

Lembrando que NÃO é obrigatório usar o "Valida Nome" se for utilizar a "Validação de CPF".  
  
## Resumo do funcionamento:  
- Ignora o assento, elimina pontos, precisa coincidir o primeiro nome, e pelo menos um dos nomes seguintes (segundo nome, ou sobrenome).   

- Exemplos:  
José Oliveira = Jose Oliveira  
José Carlos Oliveira = Jose Carlos Oliveira  
José C Oliveira = Jose Oliveira  
José C. Oliveira = Jose C Oliveira  

**Essas 4 opções seriam aceitas pela validação de nome.**

- Atenção: o formato abaixo será recusado:  
**José C.Oliveira** = pois seria considerado "Jose **COliveira**"