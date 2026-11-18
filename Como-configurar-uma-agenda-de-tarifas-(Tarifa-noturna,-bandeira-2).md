📖 O que é?
Permite aplicar tarifas diferentes por dia da semana e horário, usando Fatores Multiplicadores sobre os valores já configurados no Serviço por Região. Exemplo: fator 1,20 = 20% a mais.

Importante: Confira os valores base do serviço antes de criar a agenda. Veja [Precificação](https://github.com/devbasetecnologia/devmobility/wiki/Precifica%C3%A7%C3%A3o).

📍 Como acessar?
Configurações -> Serviços -> Serviço por Região -> (selecione o Serviço) -> Agenda Fator Tarifa

Tela de configuração da Agenda Fator Tarifa

![image](https://github.com/user-attachments/assets/8dfd8b61-4654-4988-8552-0ba1013511ec)

<html>
<body>
<!--StartFragment--><h2 style="scrollbar-width: thin; border-bottom: 1px solid rgb(48, 54, 61); padding-bottom: 0.3em; margin-top: 28px; border-top-color: rgb(48, 54, 61); border-right-color: rgb(48, 54, 61); border-left-color: rgb(48, 54, 61); color: rgb(230, 237, 243); font-family: -apple-system, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">⚙️ Campos da configuração</h2><p style="scrollbar-width: thin; color: rgb(230, 237, 243); font-family: -apple-system, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="scrollbar-width: thin;">ATENÇÃO:</strong> os campos de preço recebem um <strong style="scrollbar-width: thin;">fator</strong> (ex.: 1,20), e não um valor em reais.</p>
Nº | Campo | Função
-- | -- | --
1 | Dia | Dia da semana em que a agenda será aplicada.
2 e 3 | Horário Início / Fim AM | Período da manhã em que o fator fica ativo. Ex.: 02:00 às 11:00.
4 e 5 | Horário Início / Fim PM | Período da tarde/noite em que o fator fica ativo. Ex.: 13:00 às 22:00.
6 | Tarifa Mínima | Fator sobre a "Tarifa Mínima". Ex.: R$7,00 x 1,20 = R$8,40.
7 | Preço Base | Fator sobre o "Preço Base". Ex.: R$4,00 x 1,20 = R$4,80.
8 | Preço Distância | Fator sobre o "Preço por Km". Ex.: R$1,50 x 1,20 = R$1,80.
9 | Preço Minuto | Fator sobre o "Preço por Minuto". Ex.: R$0,30 x 1,20 = R$0,36.
10 | Adicional Faixa Preço Cidade | Fator sobre o "Valor ADICIONAL entre Cidades". Ex.: R$40,00 x 1,20 = R$48,00.
11 | Fixo Faixa Preço Cidade | Fator sobre o "Valor FIXO entre Cidades". Ex.: R$100,00 x 1,20 = R$120,00.
12 | Preço Espera | Fator sobre o "Preço Espera". Ex.: R$0,15 x 1,20 = R$0,18.
13 | Ativo | Marcado: os fatores são aplicados nos horários. Desmarcado: nenhum fator é aplicado.

<!--EndFragment-->
</body>
</html>

