Agora vamos falar sobre a primeira técnica que este treinamento irá abordar:

***

### Partição de Equivalência / _Equivalence Class Partitioning_

> **Esta técnica tem como objetivo particionar as entradas do meu teste em grupos com resultados equivalentes tendo como principal benefício a redução dos ciclos de validação.**

![Partição de Equivalência](https://github.com/commiteisoftware/tecnicas-de-testes/wiki/imgs/particao_equivalencia.jpg)

Exemplo:

> A venda de bebidas alcóolicas somente é permitida para as pessoas maiores de 18 anos.
> Em um cenário onde é validado a data de nascimento para seguir o fluxo de compra do produto, podemos dividir em dois grupos utilizando a abordagem da técnica Partição de Equivalência:

**1º Grupo:** Pessoas com menos de 18 Anos (∞ até 17)<br>
**2º Grupo:** Pessoas com mais de 18 Anos (18 até ∞)

Sendo assim, temos a certeza que qualquer dado de entrada do primeiro grupo deve produzir o mesmo resultado.

Agora, depois de aplicada a técnica, vamos selecionar quais dados de entrada serão utilizados nos testes:

**Cenário 1:** Venda de bebidas alcóolicas para menores de 18 anos; <br>
Massa de dados: Qualquer pessoa que pertença ao 1º grupo, exemplo: Pessoa com data de nascimento 01/01/2015;<br>

**Cenário 2:** Venda de bebidas alcóolicas para maiores de 18 anos;<br>
Massa de dados: Qualquer pessoa que pertença ao 2º grupo, exemplo: Pessoa com data de nascimento 01/01/1990;<br>

***

**Atenção:**

Você não precisa obrigatoriamente dividir sempre em Dois grupos, haverão casos onde teremos que particionar ainda mais nossos dados de entrada, e combiná-los com outra técnica para aumentar o poder de cobertura destes testes.
