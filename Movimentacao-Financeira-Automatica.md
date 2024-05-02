# Configuração de Movimentação Financeira Automática

Tela destinada a realizar "Débitos e/ou Créditos", em Prestadores e Passageiros (clientes), de forma automática e programada.  

Menu > Financeiro > Config. Mov. Financeiras  


![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/338a6631-389c-45a8-b757-410939da65f3)  

1- **Filtrar Cliente/Prestador:** Defina nessa campo se a movimentação será para um Cliente (passageiro) ou Prestador. Após definir, será apresentado um campo ao lado, onde será possível pesquisar e selecionar a pessoa em questão.  
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/c609df9f-a855-49f9-ac10-e9e8977df11d)
  

2- **Operação:**  Defina nesse campo se será um Débito (Retirada de Saldo) ou Crédito (Adição de Saldo).  
- ***Exemplo***: Caso realizado uma operação de "**Débito**", após a execução, será Retirado um valor do Saldo do Cliente/Motorista. Caso realizado uma operação de "**Crédito**", após a execução, será Adicionado um valor do Saldo do Cliente/Motorista.

3- **Tipo de Movimentação:**  Defina nesse campo se a movimentação será "Única" ou "Recorrente".  

***Única***: É realizado a operação apenas uma vez na data e hora que agendar, dessa forma será realizado o Débito ou Crédito do valor incluído. 
- Campo "**Data Agendamento**" é incluído a data que será executada a operação. 
- Campo "**Hora**" é incluído a hora que será realizado a operação, vale ressaltar que somente hora fechada (13, 16 etc), caso configurado 13hrs, a operação será executado entre 13hrs e 14hrs, NÃO é executado de imediato.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/c2fc2a69-3148-4002-92f6-747bcfc29ef3)


***Recorrente***: Nesta opção é possível programar para que seja realizado periodicamente um Débito ou Crédito no Saldo dos Clientes/Motorista. 
- Campo "**Tipo Intervalo**" é possível definir se deseja realizar em "Dias", "Semanas" ou "Meses". 
- Campo "**Intervalo**" é possivel configurar o intervalo de tempo que será aplicado o Débito ou Crédito do valor, o intervalo irá ser considerado com base no campo "Tipo Intervalo" se definir "Dias" o intervalo será em dias, se definir "Semanas" o intervalo será em semana e se definir "Meses" o intervalo será em mês.
- Campo "**Dia da Semana / Dia do Mês**" presente somente caso a configuração de Tipo Intervalo for de "Semanas" ou "Meses", neste campo é possível definir o dia da Semana ou do Mês que será aplicado. Caso configurado como "Semanas" e definido como 3, será considerado Terça-Feira. Caso configurado como "Mês" e definido como 16, será considerado dia 16 do mês.
- Campo "**Quantidade**" neste campo define quantas vezes será realizado a operação, caso definido 10, será gerado 10 movimentações a serem executadas nas datas correspondentes a configuração.
- Campo "**Hora**" é incluído a hora que será realizado a operação, vale ressaltar que somente hora fechada (13, 16 etc), caso configurado 13hrs, a operação será executado entre 13hrs e 14hrs, NÃO é executado de imediato.

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/ef0b0443-bcfa-4515-be2b-40713c5f2e94)


4- **Valor:** Defina aqui o valor dessa movimentação.  

5- **Lista de Movimentações:**  Nessa tabela, ficam listadas todas as movimentações realizadas por essa tela.  

