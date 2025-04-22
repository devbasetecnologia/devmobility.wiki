**Atenção**: Abaixo tem orientações apenas sobre as regras de repasse, não se esqueça de verificar os outros itens sobre o serviço por região na página dos ["Serviços por região", ou clique aqui para ser redirecionado.](https://github.com/devbasetecnologia/devmobility/wiki/Servi%C3%A7os-Por-Regi%C3%A3o)  

## Regras Para Aplicar Repasse dos Valores

Dentro do menu "Configurações > Serviços > Serviços por Região", é possivel configurar regras para aplicação de repasses diferentes dentro de uma mesma solicitação.  
- **Importante:** Caso utilize repasse configurado no "Grupo de prestadores" e/ou no "Tipo de Pagamento", lembre-se que todos os repasses são "somados" na hora do cálculo do valor da solicitação. Portanto, certifique-se de estar considerando esses fatores antes de criar as regras de repasse.  

![image](https://user-images.githubusercontent.com/73498763/136280253-a8f1bf54-db96-4158-b02c-048d40c4497d.png)

1- **"Tipo de repasse da Regra 1"**: Defina aqui modalidade/tipo de repasse de valor para a plataforma: Porcentagem ou Valor Fixo.

2- **"Valor do repasse da Regra 1"**: Defina qual será o valor do repasse da "Regra 1", lembrando que esse campo funciona de acordo com o que foi definido no parâmetro Tipo de Repasse, com porcentagem ou com um valor fixo.

3- **"Valor da Solicitação até Regra 1"**: Defina nesse o valor máximo que a solicitação deve ter, para que seja aplicado os valores de repasse conforme configurado nos campos anteriores (ao lado). Se a solicitação ficar nesse valor ou menos, será aplicada a regra definida.

4- **"Tipo de repasse da Regra 2"**: Igual a regra 1, defina aqui modalidade/tipo de repasse de valor para a plataforma: Porcentagem ou Valor Fixo.

5- **"Valor do repasse da Regra 2"**: Igual a regra 1, defina qual será o valor do repasse da "Regra 2", lembrando que esse campo funciona de acordo com o que foi definido no parâmetro Tipo de Repasse, com porcentagem ou com um valor fixo.

6- **"Valor da Solicitação até Regra 2"**: Igual ao valor da regra 1. Defina nesse o valor máximo que a solicitação deve ter, para que seja aplicado os valores de repasse conforme configurado nos campos anteriores (ao lado). Se a solicitação ficar nesse valor ou menos (porém acima da regra "1"), será aplicada a regra definida na regra 2.

7- **"Tipo de Repasse"**: Aqui é definido tudo que estiver fora das regras informadas acima, ou **caso não tenha nenhuma regra definida**, esse campo deverá ser utilizado. Defina aqui modalidade de repasse de valor para a plataforma: Porcentagem ou Valor Fixo.

8- **"Valor do Repasse"**: Aqui é definido qual o valor do repasse, quando estiver fora das regras informadas acima, ou **caso não tenha nenhuma regra definida**. Funciona de acordo com o que foi definido no parâmetro Tipo de Repasse: se no campo Valor do Repasse estiver definido o valor 10, e no campo Tipo de Repasse estiver como Porcentagem, o repasse será 10% do valor total da corrida. Se Tipo de Repasse for Valor Fixo, o repasse será de 10 reais, independente do valor da corrida.

- **Reforçando: Caso não queria utilizar regras, os campos sobre o repasse que devem ser utilizados são da "terceira linha" (campos 7 e 8), onde não há a informação de "regra". Não utilize os campos anteriores, pois podem não funcionar corretamente caso não seja informado uma regra (o valor para aplicar o repasse).**  

# Orientações 

Ao lado do título do campo, tem um pequeno ícone com a letra "i" (veja imagem abaixo), com alguma orientações para lembrar quando estiver preenchendo os campos das regras e repasses.

![image](https://user-images.githubusercontent.com/73498763/136280397-7104c535-c7bd-447e-9fc4-a4a1678b9895.png)  

## **Exemplo:**  

Segue um exemplo para ajudar no entendimento:

![image](https://user-images.githubusercontent.com/73498763/150156303-6d46fac6-9d45-4506-8e50-8fabaec1990a.png)

- Regra 1: Solicitação até 20 reais. O repasse será de 10%;  
- Regra 2: Solicitação até 40 Reais. O repasse será de 15%;  
- Se não entrar em nenhuma das regras (ou seja, se ultrapassar os 40 reais), o repasse será de 20%.  
Lembrando que é possível utilizar valores fixos ao invés de porcentagem caso deseje. E isso é apenas um exemplo para facilitar na compreensão.  
Se não quiser utilizar as regras, basta definir o valor apenas no "terceiro" campo (onde não tem regras).  

Caso não vá utilizar regras, preencha apenas a terceira linha (sem regra) conforme o print abaixo:  

![image](https://user-images.githubusercontent.com/73498763/150159152-7ddda3d0-ef42-4589-b8d5-8f82a675bb1c.png)  

Nesse caso, será 15% de repasse sempre, não será considerado regras.  

