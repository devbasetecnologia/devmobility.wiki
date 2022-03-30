Sobrepor é uma função do Android, é ele quem faz a função de sobrepor a outros apps quando a solicitação é recebida.  
**NÃO TEM COMO CRIAR ISSO SE O ANDROID NÃO VIER COM O RECURSO DISPONIVEL NA SUA VERSÃO.**  
Algumas versões do android e de alguns aparelhos especificos, não vem com esse recurso disponivel.

- Android GO (é uma das Versões que não possui o recurso)

# Funcionamento

- Não faz a pergunta ao instalar, passa direto para a parte do "enviar localização".
- Não mostrará icone flutuante (pois precisa do sobrepor), mesmo aparecendo nas configurações do app.
- Se o app estiver aberto e exibindo na tela, sem nada na frente, apenas o APP "em primeiro plano", nada mudará, a chamada tocará (e aparecerá) na tela do celular normalmente.
- Se o app estiver aberto (logado), mas não sendo exibido na tela (exemplo em "Segundo plano", ou "background", ou "minimizado"), o app NÃO exibirá a tela da chamada (justamente por não ter o "sobrepor"), e com isso chegará uma "notificação" que irá aparecer no "topo" da tela (como se fosse uma notificação "push") para avisar o motorista, e ele precisará clicar nessa "notificação" para que ele seja redirecionado a tela de "aceite" (ou recusa) da chamada recebida.
- Ele não tem como "aceitar" ou "recusar" direto pela notificação, ela apenas avisa que chegou uma solicitação e redireciona se clicar (força a abertura do app) para a tela de aceite.

- CAso o passageiro Cancele a solicitação que ja foi aceita pelo prestador, também será avisado por uma notificação (caso ele não esteja na tela), que funcionará da mesma forma do aceite, ao clicar na notificação, será redirecionado ao app com a informação de cancelamento por parte do cliente.
- Chat tambem funcionará da mesma forma, caso o app não esteja sendo exibido na tela.

Em Resumo, tudo que exige utilizar o "sobrepor", será feito através da "notificação" para esses celulares que não tem a função.