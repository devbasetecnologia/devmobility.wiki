- [Configuração](#configuração-na-plataforma)  
- [Desenhando a área no mapa](#desenhando-a-área-no-mapa)
- [Vídeo exemplificando](#exemplificando)  
- [App do Prestador](#app-do-prestador)

## Alertas de Áreas de Risco para Motoristas   

Trata-se da funcionalidade de demarcação de áreas de risco no mapa, onde o administrador do sistema pode destacar locais com histórico de segurança duvidosa.   
Isso permite que os motoristas sejam avisados quando uma viagem tiver origem ou destino em uma dessas áreas, proporcionando uma camada extra de segurança.   Esse recurso, ajuda garantir tranquilidade para os motoristas em todos os trajetos.   

### **ATENÇÃO:**
- A(s) Área(s) de risco, deve(m) ser **definida(s) manualmente pelo administrador** da plataforma. 
- Essa área **NÃO é definida automaticamente pelo sistema.**  
- As áreas configuradas são **somente informativas**, para que os motoristas tenham ciência sobre o endereço.
- Caso tenha áreas de risco configuradas, elas **NÃO interferem no envio de chamadas**, e **NEM nos valores aplicados na solicitação**. São meramente informativas.  

## Configuração na Plataforma    

**Menu: "Configurações > Serviços > Áreas de risco"**  

Ao acessar esse menu, o Administrador poderá cadastrar quantas áreas de risco desejar. Basta clicar em "+ Nova área de risco".
Caso já tenha configurado outras, será apresentado na tela, e é possível editá-las se desejar, clicando no ícone que representa uma "caneta", conforme print abaixo.  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/3e461c80-768c-4bb2-be49-3c229893ddc0)  

Após clicar em "nova área de risco", será apresentado alguns campos necessários para criar a área de risco.  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/97590593-ee6f-41c1-9505-7eebb29d2769)  

1- **Descrição**: Defina o nome para área de risco.  

2- **Ativo**: Marque essa opção para deixar a área criada ativa. Se deixar desmarcado, a área não será apresentada quando ocorrer uma solicitação nela (veja mais abaixo como é informado no app do prestador, caso ela esteja ativa no endereço).    

3- **"Hora do início e Fim"**: Defina aqui um horário de início e fim, para que a área de risco seja informada ao prestador. Se quiser que seja avisada o tempo todo, defina conforme está na imagem (Início "00:00 hrs" e Fim "23:59").   

4- **Vincular Serviço por Região e Área de risco**: Escolha a Filial, Região e o Serviço por Região que essa área de risco deve ser considerada.  

5- **Incluir**: Após definir a Filia/Região/Serviço, basta clicar em "Incluir", para que ele seja considerado nas solicitações desse serviço. É possível adicionar outros serviços e também outras Filiais e Regiões para considerar nessa mesma área de risco, basta repetir o "passo 4" e clicar em "Incluir" novamente a cada serviço que escolher.  

### Desenhando a área no mapa  

Depois de preencher os campos acima, na parte mais abaixo da tela, se encontra o mapa, onde é possível "desenhar" a área de risco desejada.
Por padrão, o sistema já apresenta um "triangulo" (os 3 pontos mínimos para desenhar uma área no mapa). O Administrador deve clicar nos pontos e arrastar para definir a área.  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/20500a41-55d3-4a24-b8a7-2f68057e0219)  

Por fim, após terminar de desenhar a área no mapa, basta clicar em "Gravar" para salvar a área desejada.  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/79ee7c12-24bb-4756-945e-e12a26f897c9)
  

1- **Gravar**: Após definir todos os campos, e fazer o desenho da área de risco, basta clicar em Gravar para salvar as alterações.  

2- **Reposicionar**: Esse botão, como o nome já sugere, serve para reposicionar os pontos no mapa, ou seja, desfazer o que o admin já tenha alterado, voltando os pontos (o desenho) ao formato padrão de quando a tela é acessada.  

3- **Voltar**: Clique aqui caso queira "desfazer" ou "cancelar" as alterações realizadas nessa configuração.  


### Exemplificando  
**Abaixo segue um vídeo mostrando os passos para auxiliar nessa configuração e como "arrastar" ou "apagar" os pontos no mapa.**

- Aqui é como criar uma área, definir nome, ativar, definir horários e serviços:  

![Area risco 1](https://github.com/devbasetecnologia/devmobility/assets/73498763/b16d638f-9f3d-4f1b-a1f2-4c40b1b62373)
  
- Após fazer os passos acima, basta "desenhar" a área no mapa, apenas arrastando as bolinhas. Note que conforme arrasta o ponto (bolinha), são gerados outros pontos para conseguir definir melhor a região desejada. Clicando com o botão direito do mouse, é possível EXCLUIR um ponto (uma bolinha) para redesenhar se necessário. Por fim, basta clicar em "Gravar" para salvar a área de risco.  
 Veja o video abaixo para ajudar na compreensão.  

![Area risco 2](https://github.com/devbasetecnologia/devmobility/assets/73498763/3843cd52-dd3a-4689-970f-63b1faf3e728)  


## App do Prestador  

No momento do aceite, o prestador pode verificar se os endereços (tanto origem, como destino) pertencem a uma área de risco.
Ao lado de cada endereço, será apresentado um ícone de "atenção" em vermelho, caso seja uma área de risco (veja o print abaixo de exemplo).  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/15522efc-fc7f-4b1e-b347-8d2ed39a0110)  

- Isso é a única coisa que muda se o endereço for definido a uma área de risco pelo administrador da plataforma.  
**Nada mais é alterado.**  
 
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/1b2420dc-3e16-46b8-b82d-da996dbf74b0)


