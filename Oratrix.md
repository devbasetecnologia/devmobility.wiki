

Quando um cliente que não tem cadastro tenta solicitar pelo whatsapp:  

![image](https://user-images.githubusercontent.com/73498763/137383158-e5578f03-0f53-4929-9478-60a6ef0c356e.png)  


ORATRIX DUVIDAS

#### - O cliente se cadastra tambem pelo whatsapp?... ou ele tem que ser cadastrado previamente através do app?

R.: O sistema cria só um cadastro de pré-cliente, igual quando o prestador informa os dados do cliente na maçaneta.
Se o cliente baixar o app, depois, ele vai ter que entrar no cadastro, e na hora que ele informar o telefone, o sistema vai preencher os dados que já tem, e pedir os demais "faltantes", exemplo: cpf.
Caso o cliente já tenha cadastro no sistema, a integração identificará pelo número do telefone que ele está usando (que precisa ser o mesmo do cadastro) e avisará que ele já possui cadastro, e com isso dará andamento na solicitação.

#### - Tem como fazer pagamentos de posse da plataforma, como saldo, cartão de crédito direto no app? ...posso usar as ferramentas de pagamento do whatsapp/facebook pay?

R.: Não, não é possivel fazer pagamentos de posse da plataforma. Somente de posse do prestador mesmo.

#### - Como o motorista vai entrar em contato com o passageiro pelo chat?

R.: O motorista poderá ligar para o passageiro, desde que o cadastro estiver com o número correto.
Já o contrário não será possivel (cliente ligar para motorista)
Não há como conversar por chat do sistema dessa forma.

#### - É possível o cliente enviar a localização?

R.: Sim, ele pode escolher o local no mapa se preferir, ao invés de digitar os endereços.

#### - Taxa de cancelamento, vai apenas para o cadastro deste cliente?

R.: Sim, se tiver taxa de cancelamento, deve ir para o cadastro desse cliente (ou pré cliente).


#### - Porque o custo de 100 reais para Devbase?

R.: Tem esse custo por que teremos que publicar API Externa ... trata-se de um recurso "extra" diretamente na infra estrutura ... e esse recurso exige mais processamento ... e consequentemente teremos um custo adicional para disponibilizar isso.
