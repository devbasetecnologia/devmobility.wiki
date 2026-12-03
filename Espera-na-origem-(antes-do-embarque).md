
# Espera na origem (antes do embarque)

## 1. O que é essa funcionalidade?

A funcionalidade **Espera na origem** permite configurar a cobrança pelo tempo que o prestador aguarda o passageiro no local de embarque antes de iniciar a viagem.

É possível ativar ou desativar a cobrança, definir um período de tolerância gratuito e estabelecer o valor cobrado por minuto excedente.

## 2. Como configurar?

A configuração possui três campos:

### 2.1. Cobrar a espera na origem

Define se a cobrança pelo tempo de espera estará ativada ou desativada.

Existem duas opções:

- **Automático:** ativa a cobrança da espera. A contagem acontece a partir do aviso de chegada do prestador na origem até o início da viagem.
- **Não cobrar:** desativa a cobrança pelo tempo de espera.

Para viagens agendadas, a contagem considera o horário marcado.

**Importante:**
- Quando ativada, a cobrança aparece separadamente no recibo da viagem.
- O valor não é cobrado automaticamente via PIX pelo aplicativo.
- O valor também não é cobrado pelo cartão através do gateway de pagamento.
- O valor é adicionado ao saldo devedor do cliente, que poderá realizar o pagamento em uma próxima corrida.

### 2.2. Tolerância na origem (min)

Define quantos minutos de espera serão permitidos sem cobrança.

O valor mínimo permitido é de 1 minuto.

Após ultrapassar o período de tolerância, o sistema cobra somente o tempo excedente, considerando também os minutos fracionados.

**Exemplo:**

Considerando uma configuração de 2 minutos de tolerância:

- Tempo total de espera: 5 minutos.
- Tolerância gratuita: 2 minutos.
- Tempo excedente cobrado: 3 minutos.

Nesse cenário, somente os 3 minutos excedentes serão cobrados.

### 2.3. Preço por minuto na origem

Define o valor cobrado por minuto excedente de espera.

Esse campo é obrigatório para que a cobrança seja realizada.

**Exemplo de configuração:**

- Preço por minuto: R$ 1,00.
- Tempo total de espera: 5 minutos.
- Tolerância: 2 minutos.
- Tempo cobrado: 3 minutos.

**Cálculo:**

3 minutos × R$ 1,00 = **R$ 3,00**

**Importante:** A tabela dinâmica não multiplica esse valor. Portanto, o preço informado nesse campo é utilizado diretamente no cálculo da espera.

## 3. Como funciona o pagamento?

O valor referente à espera na origem não é processado automaticamente pelo gateway de pagamento.

Isso significa que:

- Não ocorre cobrança automática via PIX pelo aplicativo.
- Não ocorre cobrança automática no cartão pelo gateway.
- O valor fica registrado no saldo devedor do cliente.
- O cliente poderá quitar esse valor em uma próxima corrida.

## 4. Onde visualizar a cobrança?

Quando houver cobrança de espera na origem, o valor será apresentado separadamente no recibo da viagem.

Dessa forma, é possível identificar o valor correspondente ao serviço de transporte e o valor referente ao tempo de espera.

## 5. Resumo da funcionalidade

| Configuração | Finalidade |
|---|---|
| Cobrar a espera na origem | Ativa ou desativa a cobrança |
| Automático | Realiza a contagem automática da espera |
| Não cobrar | Desativa a cobrança |
| Tolerância na origem | Define os minutos permitidos sem cobrança |
| Preço por minuto na origem | Define o valor cobrado por minuto excedente |

## 6. Observações importantes

- A cobrança é referente ao período de espera antes do embarque.
- O período de tolerância não é cobrado.
- Somente o tempo excedente à tolerância é considerado no cálculo.
- O cálculo considera minutos fracionados.
- O valor é apresentado separadamente no recibo.
- O valor é adicionado ao saldo devedor do cliente para pagamento em uma próxima corrida.
- A tabela dinâmica não altera o preço por minuto configurado.
