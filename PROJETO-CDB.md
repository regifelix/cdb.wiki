

## Contexto

---

Os Certificados de Depósito Bancário (**CDB**) são títulos privados representativos de depósitos a prazo feitos por pessoas físicas ou jurídicas. Podem emitir CDB: os bancos comerciais, múltiplos, de investimento, de desenvolvimento e a Caixa Econômica Federal.

Consulte mais informações sobre o **[CDB](https://blog.toroinvestimentos.com.br/o-que-e-cdb-investimentohttps://blog.toroinvestimentos.com.br/o-que-e-cdb-investimento)** e o [**CDI**](https://blog.nubank.com.br/cdi-o-que-e/).

## Desafio

---

Criar um serviço para calcular o valor de um CDB pós fixado indexado ao CDI em uma data específica e uma página web em que esses dados calculados serão expostos.

### Dados de entrada

- Data inicial do investimento
- Taxa do CDB
- Data atual

### Dados de saída

- Lista de preços unitário do CDB entre a data inicial do investimento e a data atual

### Formato da entrada

```json
{
	"investmentDate":"2016-11-14",
  "cdbRate": 103.5,
  "currentDate":"2016-12-26"
}
```

### Formato da saída

```json
[{
	"date": "2016-12-26",
	"unitPrice": XX.XX
},
{
	"date": "2016-12-25",
	"unitPrice": YY.YY
},
{
	"date": "2016-12-24",
	"unitPrice": ZZ.ZZ
}]

```

## Requisitos

---

A página deve ser uma **single page application** criada utilizando o framework Angular, React ou Vue. O backend deve ser feito em NodeJS.

A aplicação deve ser capaz de, dado uma quantidade de CDB investido e um período inicial e final:

- Mostrar o resultado final calculado;
- Expor em um gráfico a evolução do valor calculado no dado período;
- Será considerado um diferencial se a aplicação for hospedada em algum serviço na nuvem, como por exemplo [Heroku](https://www.heroku.com/) ou [AWS](https://aws.amazon.com/pt/).

## Market Data do CDI

Disponibilizamos a série histórica do CDI em formato CSV [aqui](https://gorila-blog.s3-us-west-2.amazonaws.com/CDI_Prices.csv). 

Esperamos que você importe os dados na seu serviço para realizar consultas de forma eficiente.

## Regras para o cálculo

---

### Cálculo da taxa CDI acumulada até a data atual

Para obter-se o preço unitário do CDB na data atual, atualiza-se a preço na data de investimento pela taxa CDI acumulada entre a data de investimento e a data atual.

$$TCDI_{acumulado}=\prod_{k=1}^n(1+TCDI_k×\frac{TCDB}{100})$$

- TCDI_acumulado: produtório das taxas CDI com uso do percentual destacado, da data inicial (inclusivo) até a data final (exclusivo), calculado com arredondamento de 8 (oito) casas decimais.
- n: Número total de taxas CDI (dias úteis), sendo “n” um número inteiro.
- TCDB: taxa do CDB
- TCDI: taxa CDI, expressa ao dia, calculada com arredondamento de 8 (oito) casas decimais.

### Cálculo da taxa do CDI

$$TCDI_k = (\frac{CDI_k}{100} +1)^{\frac{1}{252}} - 1$$

- CDI_k: taxa CDI informada com duas casas decimais

**Observações:**

- ****Efetua-se o produtório dos fatores diários , sendo que a cada fator diário acumulado, trunca-se o resultado com 16 (dezesseis) casas decimais e aplica-se o próximo fator diário, assim por diante até o último fator diário considerado.
- Uma vez os fatores diários estando acumulados como descrito acima, considera-se o fator resultante TCDI acumulado com 8 (oito) decimais com arredondamento.

### Exemplo de cálculo

- Data Inicial do investimento: 14 de Novembro de 2016
- Taxa do CDB: 103,5
- Data atual: 26 de dezembro de 2016

[Lista de valores de historicos do CDI](https://www.notion.so/e5f26960122647b4a3f3e5fd7f5d2210)

[Cálculo](https://www.notion.so/509659176ee44431b0bbe332ba4482a9)

- Resultado TCDI_acumulado: 1.01544545
- Preço unitário do CDB: 1000 x 1.01544545 =1015.44545 (o preço inicial do CDB é sempre R$1000,00)

Os dados de cálculo podem ser comparados com a calculadora oficial da B3 

[https://calculadorarendafixa.com.br](https://calculadorarendafixa.com.br/)

## Entrega

---

A entrega deve ser feita em até **uma semana.**

**O que e como entregar?**

O participante deve responder ao email informando os links do repositório contendo o código-fonte e do serviço *deployado*. 

O repositório deve conter um arquivo **README.md** com instruções do passo a passo de como rodar sua aplicação e eventuais instruções complementares.

**O que será avaliado do participante?**

- Atitude em relação a uma tarefa desafiadora.
- Capacidade de lidar com problemas complexos
- Criatividade da solução:
    - Se a mesma possui alguma funcionalidade a mais do que o pedido *<cough>tests<cough>*
    - Se o que esperávamos do participante nos surpreendeu pela criatividade
- Design da solução:
    - Desempenho: O(1)? O(n)? O(n^2)?
    - Utilização eficiente dos recursos do hardware (processamento e memória)
- Qualidade do código:
    - Organização
    - Facilidade de entendimento / Código comentado
    - Modularização
    - Indentação
