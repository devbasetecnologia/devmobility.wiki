### Mensagem ‐ Simulações em Contingência na Dashboard

Referente a mensagem que aparece na Dashboard (veja print mais abaixo):  
**"Atenção Há um grande número de simulações caindo em contingência. Verifique sua conta de API de mapas configurada nos campos de Directions!"**  
**"Filial: Matriz teve XX simulações em contingência."**     

Trata-se de uma mensagem apenas informativa ao administrador.

Essa mensagem será apresentada, caso ocorra em sua plataforma de 5% das simulações gerais no dia que utilizaram uma outra API, diferente da qual está configurado no campo "Directions" em sua plataforma, no campo "Calcular Valores" (Configurações > APIs/Integrações > Configurações de Maps)   

Isso geralmente pode ocorrer por três motivos:   
- Alguma pendência na sua conta de mapa (ex. não conseguiu processar o pagamento, cartão vencido, etc).   
- A API atual configurada no Directions não possuir no banco de dados deles, as informações para a conclusão da rota.  
- Alguma instabilidade no serviço da API de mapa configurada atualmente.  

De qualquer forma, sempre recomendamos que acesse sua conta da API e verifique se realmente não tem uma pendência.  

 Veja print de exemplo abaixo:  

![image](https://github.com/user-attachments/assets/fa5deea1-2748-43c5-8c69-dd35d4ea4114)     


Mais informações sobre as configurações de mapa, você pode verificar no link abaixo:  
https://github.com/devbasetecnologia/devmobility/wiki/Configura%C3%A7%C3%A3o-Mapas
