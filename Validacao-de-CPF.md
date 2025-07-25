## Orientações sobre a Validação de CPF   

O sistema está integrado com a plataforma da empresa "Exato Digital" para realizar essa consulta e validação de CPF na receita.   
A contratação deve ser feita diretamente com a DevBase. Trata-se de uma empresa terceira, que realiza a consulta de CPF e nome, diretamente com a Receita Federal. Nós mesmos fazemos o contato e configuração com eles para te facilitar.
O valor atual é de R$ 0,23 centavos por consulta, mas esse valor pode ser reajustado pelo fornecedor.
Caso faça a contratação, esse valor será adicionado na mensalidade da sua plataforma, conforme quantidade de utilização (consultas).

Após contratado, e ativado no sistema, o app irá consultar se o CPF é válido no momento do cadastro. Para Passageiros e Prestadores.

A contratação desse serviço, ainda permite utilizar as funções de Antifraude (somente para passageiros nesse caso). Você pode verificar mais sobre o Antifraude [nesse tópico, clique aqui](https://github.com/devbasetecnologia/devmobility/wiki/Antifraude).

- **"Valida CPF na Receita"** = que apenas validará se o CPF informado no momento do cadastro é válido (e nada mais).  
 
 **Observação:** Se o CPF não for válido aparecerá a seguinte mesnagem: **Documento deve ser válido**, assim como na imagem abaixo:


<img width="376" height="664" alt="image" src="https://github.com/user-attachments/assets/37022f1f-d53e-473e-8620-335832db47c0" />
 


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

**Caso seja recusado** Irá aparecer a seguinte mensagem: **Nome Informado incompatível com CPF**, assim como na imagem abaixo:

<img width="325" height="650" alt="image" src="https://github.com/user-attachments/assets/42537356-bcef-49da-a924-5e1893304a26" />


