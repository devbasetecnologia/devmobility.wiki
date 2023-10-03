 ## Opção: Utilizar código para confirmar viagens

**Atenção: Essa função somente funcionará se ambos os apps de passageiro e prestador estiverem acima da versão 7.2**.  
Caso um dos apps esteja abaixo dessa versão, não será apresentada a tela de código para ambos apps (mesmo que tenha sido configurada no serviço por região).  
  
---
 Com o objetivo de proteger os usuários tanto os prestadores quanto os clientes, o código de verificação é uma ferramenta simples, mas eficaz, para garantir a sua segurança e a qualidade dos usuários do aplicativos. Você já deve ter usado algum aplicativo que pede um código de verificação para confirmar a sua identidade, esse código é uma sequência de números, que serve para garantir a segurança.

Para utilizar esse códigos é necessário habilitar nos detalhes do Serviço por Região no campo "Dados do Serviço por Região" a opção "Exige Código Verificador "

O caminho para acessar esse cadastro é: **Configurações > Serviços > Serviços por Região**

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/c74e7d73-0f9d-4e1c-8908-7773dfc78cde)

Pode ser selecionado entre dois modos de utilização ou desabilitar.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/9728fc46-00fc-4ba7-ae66-fab4af2a5a34)

## Desabilitar [1].
Nesse modo a viagem prossegue sem a necessidade do cliente informar, nem do prestador digitar o código de verificação.

## Habilitar [2].

Ao escolher o modo "Habilitar" quando o prestador chegar no local de embarque o cliente deve informar um código gerado no aplicativo. Somente após o prestador inserir o código será possivel iniciar a solicitação.

O cliente pode visualizar o código na parte inferior do aplicativo.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/5a37d5dc-2457-484e-b300-33754cc05e8c)

Quando o prestador desliza o botão para iniciar a solicitação surge um Pop-up para que seja inserido um código.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/8cb2d7b9-bfff-4b67-9f43-8a285f27223e)

Somente após digitar o código, o prestador conseguirá prosseguir com a Viagem.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/50d7719f-3fd5-44c4-adec-ed05b0ef206e)
 
## Habilitar com Sugestão [3]

Ao escolher o modo "Habilitar com Sugestão" quando o prestador chegar no local de embarque e tenta inicia a viagem, surge um Pop-up com algumas sugestões de códigos, se o prestador escolhe a sequência correta consegue prosseguir com a viagem. Mas se o prestador escolhe a sugestão errada surge um novo Pou-up para digitar o código correto.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/6820414d-4504-4e02-910e-227ec0fb6efd)

OBS: Não há um limite de tentativas de inserir o código, mas o prestador somente conseguirá iniciar a viagem após informar código corretamente.  