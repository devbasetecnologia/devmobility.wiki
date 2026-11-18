📖 O que é?
Permite aplicar tarifas diferentes por dia da semana e horário, usando Fatores Multiplicadores sobre os valores já configurados no Serviço por Região. Exemplo: fator 1,20 = 20% a mais.

Importante: Confira os valores base do serviço antes de criar a agenda. Veja [Precificação](https://github.com/devbasetecnologia/devmobility/wiki/Precifica%C3%A7%C3%A3o).

📍 Como acessar?
Configurações -> Serviços -> Serviço por Região -> (selecione o Serviço) -> Agenda Fator Tarifa

Tela de configuração da Agenda Fator Tarifa

![image](https://github.com/user-attachments/assets/8dfd8b61-4654-4988-8552-0ba1013511ec)

⚙️ Campos da configuração
ATENÇÃO: os campos de preço recebem um fator (ex.: 1,20), e não um valor em reais.

![image](https://github.com/user-attachments/assets/74dac23c-a9bd-4087-b425-ce7c8eab301d)

🚫 Regra importante: sem sobreposição de horários
Para cada dia e horário vale apenas um fator. Se existe uma agenda na Quinta-Feira das 06:00 às 10:00, não é possível criar outra dentro desse intervalo, mas é possível criar uma das 10:01 às 11:00.

🚀 Como funciona na prática?
Ao chegar o horário configurado, o app do Cliente passa a calcular com os novos valores.

ATENÇÃO: se o cliente fizer a simulação antes do horário da agenda e criar a solicitação depois, o fator não será aplicado.

⚠️ Fator não aplicou? Confira
☐ A agenda está Ativa

☐ Dia da semana e horário estão dentro do intervalo configurado

☐ A simulação não foi feita antes do horário e a solicitação depois

☐ Os campos foram preenchidos com fator (ex.: 1,20), não com reais

💼 Boas práticas
✔ Faça alterações fora do horário de maior movimento.

✔ Sempre realize uma corrida de teste após criar ou alterar uma agenda.

✔ Registre as configurações anteriores antes de grandes mudanças.

📞 Precisa de ajuda?
Entre em contato com o Suporte DevBase.
