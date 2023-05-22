## Alertas de Áreas de Risco para Motoristas   

(AINDA EM DESENVOLVIMENTO)  

Trata-se da funcionalidade de demarcação de áreas de risco no mapa, onde o administrador do sistema pode destacar locais com histórico de segurança duvidosa.   
Isso permite que os motoristas sejam avisados quando uma viagem tiver origem ou destino em uma dessas áreas, proporcionando uma camada extra de segurança.   Esse recurso, ajuda garantir tranquilidade para os motoristas em todos os trajetos.    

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



Abaixo segue um vídeo mostrando os passos para auxiliar nessa configuração e como "arrastar" ou "apagar" os pontos no mapa:  



![firefox_G7Zkvo7Pb1](https://github.com/devbasetecnologia/devmobility/assets/73498763/fc7d2093-cf1e-4af2-a9ee-b5c39da4e351)  






## App do Prestador  

No momento do aceite, o prestador pode verificar se os endereços (tanto origem, como destino) pertencem a uma área de risco.
Ao lado de cada endereço, será apresentado um ícone de "atenção" em vermelho, caso seja uma área de risco (veja o print abaixo de exemplo).  

![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/15522efc-fc7f-4b1e-b347-8d2ed39a0110)  

Isso é a única coisa que muda se o endereço for definido a uma área de risco pelo administrador da plataforma.  
Nada mais é alterado.  
 
![image](https://github.com/devbasetecnologia/devmobility/assets/73498763/1b2420dc-3e16-46b8-b82d-da996dbf74b0)


