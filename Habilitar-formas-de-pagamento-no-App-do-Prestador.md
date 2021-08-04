

Esta opção possibilita o prestador escolher quais formas de pagamento prefere (a depender da liberação desta função pelo administrador);


![image](https://user-images.githubusercontent.com/73498763/128240314-fd71df1a-bc80-421f-9931-8ac1c5c0fc3e.png)  

**1- **Forma de pagamento que o prestador aceita para o pagamento das Solicitações.

**2 - **Forma de pagamento que o prestador pode ativar e inativar pelo app.  
Ex: Prestador trabalha anoite e o mesmo não quer receber Dinheiro anoite por conta de assaltos, o mesmo pelo app consegue inativar a opção dinheiro e as outras formas de pagamento que o prestador tem posse.

**Atenção:** Para esta função funcionar no Menu Financeiro> Tipo de Pagamento> a opção "permite Prestador Desabilitar" precisa estar ativa nos meios de pagamento que o administrador quer liberar para o prestador inativar.

![image](https://user-images.githubusercontent.com/73498763/128245229-32908992-3e70-48a9-81d6-c257c1f31023.png)  






App Prestador:  

![image](https://user-images.githubusercontent.com/73498763/128243696-bb8b19ce-6e21-448a-876e-b171568ce15c.png)


--------

Essa coluna nova Habilitado Prestador, o prestador pode marcar ou desmarcar no App. E o admin pode marcar ai também.

Exemplo: Se o admin liberar a máquina de cartão como pagamento para um motorista...o motorista pode deixar marcado lá pra usar quando ele tiver com a maquina...mas se um dia não tiver com ela, ou acabar a bateria, ou algo semelhante...ele pode desmarcar lá para não usar , sem precisar pedir pro admin.

Em resumo: agora pra forma de pagamento valer mesmo para o motorista, precisa estar ligada essas duas flags.
 
Ativo (liberado pelo admin, só o admin consegue liberar, como já era antes),
e Habilitado Prestador (o admin consegue marcar/desmarcar, e o prestador tb, desde que esteja com o app novo).

-------------------

OBS: para os registros antigos, não precisam se preocupar, pois estamos marcando já o habilitado prestador para todos os registros antigos que já estavam ativos. Não precisa fazer nenhuma ação para os pré-existentes.

Só pra os novos que é interessante se atentar a isso, pois se marcar só o ativo, e não marcar o habilitado prestador, não vai "valer" (pelo menos até o prestador marcar lá por conta própria).