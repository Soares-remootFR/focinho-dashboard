# 🐾 Dashboard de vendas · Focinho

![Painel de vendas da Focinho em modo escuro, com cartões de indicadores, gráfico de receita e margem por mês e gráficos por categoria, canal e região](docs/dashboard.png)

Painel interativo de vendas de uma loja online de produtos pet, a Focinho. Ele compara o **ano atual com o mesmo período do ano anterior** e responde a três perguntas: quanto a loja vendeu e quanto sobrou, quais canais e categorias puxam o resultado, e onde o dinheiro está sendo perdido (cancelamento, devolução e desconto).

> **Dados fictícios.** Todos os pedidos e valores deste projeto são fictícios, por isso o repositório é público.

É uma página HTML única (HTML, CSS e JavaScript, com gráficos em Chart.js), sem servidor e sem etapa de build. Foi construída em conversa com o Claude, e este documento conta o caminho, do problema ao resultado.

**Demonstração:** `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/` (troque pelo endereço do seu repositório depois de ativar o GitHub Pages)

---

## Sumário

1. [Início: o problema e os dados](#1-início-o-problema-e-os-dados)
2. [Meio: como o dashboard foi construído](#2-meio-como-o-dashboard-foi-construído)
3. [Fim: resultado e insights](#3-fim-resultado-e-insights)
4. [Como usar o painel](#4-como-usar-o-painel)
5. [Publicar no GitHub Pages](#5-publicar-no-github-pages)
6. [Limitações e próximos passos](#6-limitações-e-próximos-passos)

---

## 1. Início: o problema e os dados

### A pergunta

A dona da loja queria entender como está 2026 em relação ao mesmo período de 2025:

- quanto a loja vendeu e quanto sobrou de lucro;
- quais canais e categorias puxam o resultado;
- onde se está perdendo dinheiro: cancelamento, devolução e desconto.

Além disso, queria um filtro de canal que mudasse todos os números juntos.

### Os dados

| Planilha | Conteúdo | Papel |
|---|---|---|
| `Base_Pedidos_Focinho` | 2.341 pedidos, de 01/01/2025 a 30/09/2026 | Histórico principal |
| `Pedidos_Outubro` | 85 pedidos, de 01/10 a 20/10/2026 (IDs P-12342 a P-12426) | Continuação da base |

Este modelo do painel traz as duas planilhas já unidas: **2.426 pedidos, de 01/01/2025 a 20/10/2026**. Colunas usadas: data, canal (Site, Marketplace, App, WhatsApp), categoria, produto, quantidade, desconto, valor total, custo, cupom, região e status (Entregue, Devolvido, Cancelado).

### Validações antes de qualquer gráfico

- A planilha de outubro continua a numeração da base, sem sobreposição.
- Nenhum ID de pedido duplicado.
- O valor total de cada pedido bate com quantidade × preço − desconto.

### Regras de negócio (não estavam na planilha)

1. **Faturamento e lucro contam só pedidos `Entregue`.** Cancelados e devolvidos saem dessas contas, mas o dinheiro deles é mostrado à parte.
2. **O Marketplace fica com 15% de comissão** de cada venda, que deve ser descontada do lucro desse canal.

Definições usadas no painel:

- **Receita líquida** = soma do valor total dos pedidos entregues (já com o desconto abatido).
- **Margem bruta** = (receita − custo dos produtos) ÷ receita. Não há frete, imposto nem taxa de marketing nos dados.
- **Devoluções e cancelamentos** = percentual dos pedidos com esse status.
- **Mesmo período** = do dia 1º de janeiro até a última data com pedidos, nos dois anos.

---

## 2. Meio: como o dashboard foi construído

### Passo 1: juntar e conferir os dados

As duas planilhas foram lidas do Google Drive, unidas e validadas (ver acima). Com a base conferida, começou o painel.

### Passo 2: primeiro dashboard

A primeira versão trouxe indicadores, receita e margem por mês, receita por categoria, canal e região, os produtos que mais vendem e o efeito dos cupons. Como o tipo de artefato "Dashboard" não estava disponível, o painel foi feito como página HTML.

### Passo 3: o visual

O pedido foi um painel com cara profissional: fundo escuro com degradê suave, cartões e gráficos em painéis que parecem de vidro (meio transparentes, com borda fina e brilho leve), poucas cores (azul e roxo) e números grandes. Duas outras direções de design (Notion e Framer) também foram testadas em arquivos separados, e o estilo vidro foi o escolhido.

### Passo 4: cartões com contexto

Os cartões passaram a mostrar não só o valor, mas **de onde ele vem e para onde vai**: a variação contra o mesmo período do ano anterior e uma linha de tendência dos últimos 12 meses. Uma versão intermediária trazia também mês anterior, acumulado do ano e origem do valor, mas ficou carregada. A versão final é **minimalista e horizontal**, no formato de cartão clássico (mais largo que alto): nome, valor, variação contra o ano anterior e uma mini linha de tendência, com os 7 cartões lado a lado acima do gráfico mensal. A descrição de cada indicador aparece ao passar o mouse.

### Passo 5: filtros

Os filtros de período (De e Até) foram trocados por **Mês** e **Ano**. Ficaram também os filtros de **Canal**, **Categoria** e **Região**. Todos os números, gráficos e tabelas mudam juntos.

### Passo 6: modo escuro e claro

Um botão no topo alterna entre o modo escuro e o modo claro. A escolha fica guardada no navegador.

### Passo 7: gráfico mensal

A linha de margem foi trazida para a frente das barras, e o mês escolhido fica em destaque (as outras barras ficam mais apagadas).

### Passo 8: clique nas barras para filtrar

Clicar em uma barra filtra o painel inteiro:

- **Receita por categoria, canal ou região:** aplica o filtro correspondente. O gráfico clicado continua mostrando todas as barras, com a escolhida em destaque, para você poder trocar de seleção.
- **Receita mensal:** aplica o mês e o ano daquela barra.
- **Clicar de novo na mesma barra** remove o filtro.

---

## 3. Fim: resultado e insights

### Resultado: 1º de janeiro a 20 de outubro, 2026 contra 2025

| Indicador | 2026 | 2025 | Variação |
|---|---|---|---|
| Receita líquida | R$ 149.700 | R$ 113.222 | +32,2% |
| Pedidos entregues | 1.109 | 832 | +33,3% |
| Ticket médio | R$ 135 | R$ 136 | −0,8% |
| Margem bruta | 42,5% | 43,3% | −0,9 p.p. |
| Descontos dados | R$ 4.933 | R$ 1.227 | +302% |
| Devoluções | 3,9% | 4,8% | −0,9 p.p. |
| Cancelamentos | 3,5% | 2,5% | +1,1 p.p. |

### Insights

**1. A loja cresce em volume, não em ticket.** O ticket médio ficou parado em cerca de R$ 135, e o crescimento de mais de 30% na receita vem de mais pedidos. A margem caiu quase 1 ponto.

**2. Os descontos quadruplicaram, e um cupom explica a maior parte.** O VOLTA30, usado só em julho de 2026 (88 pedidos), responde por cerca de 77% dos descontos de 2026. Os meses de campanha vendem mais pedidos, mas com margem bem menor:

| Cupom | Margem dos pedidos entregues |
|---|---|
| Sem cupom | 44,0% |
| BEMVINDO10 | 39,4% |
| BLACKPET (somente nov/2025) | 29,7% |
| VOLTA30 (somente jul/2026) | 18,7% |

**3. As devoluções melhoraram, mas os cancelamentos pioraram.** As devoluções caíram de 4,8% para 3,9%, enquanto os cancelamentos subiram de 2,5% para 3,5%.

**4. O Marketplace é o maior canal em receita (cerca de 39% do total) e também o que mais devolve.** Em 2026, 5,4% dos pedidos dele foram devolvidos. Considerando todo o histórico, a taxa é de 6,9%, contra algo entre 3,3% e 3,8% no App e no Site e 0,5% no WhatsApp.

**5. Quem puxa o crescimento por categoria** (lucro antes da comissão, jan a set):

| Categoria | 2025 | 2026 |
|---|---|---|
| Ração | R$ 18.550 | R$ 21.382 |
| Farmácia | R$ 7.020 | R$ 11.766 |
| Acessórios | R$ 5.203 | R$ 7.847 |
| Petiscos | R$ 4.770 | R$ 6.723 |
| Higiene | R$ 6.077 | R$ 6.790 |
| Brinquedos | R$ 3.582 | R$ 4.707 |

Ração continua sendo a maior em valor, mas **Farmácia** é a que mais cresce (+68%), seguida de Acessórios e Petiscos.

**6. Depois da comissão de 15%, o Site é o canal mais lucrativo, não o Marketplace** (jan a set de 2026, só pedidos entregues):

| Canal | Faturamento | Lucro antes da comissão | Comissão | **Lucro de verdade** | Margem |
|---|---|---|---|---|---|
| Site | R$ 44.377 | R$ 19.078 | – | **R$ 19.078** | 43,0% |
| Marketplace | R$ 55.255 | R$ 23.204 | R$ 8.288 | **R$ 14.916** | 27,0% |
| App | R$ 31.601 | R$ 13.203 | – | **R$ 13.203** | 41,8% |
| WhatsApp | R$ 8.325 | R$ 3.730 | – | **R$ 3.730** | 44,8% |
| **Total** | R$ 139.558 | R$ 59.215 | R$ 8.288 | **R$ 50.927** | 36,5% |

Sem a comissão, o Marketplace parecia o canal que mais puxava o lucro. Com ela, o lucro total de 2026 cai de R$ 59.215 para R$ 50.927, e o crescimento sobre 2025 fica em cerca de 28%, não 31%.

**7. Dinheiro que não virou venda (jan a set de 2026).** Cancelados: 40 pedidos, R$ 5.451. Devolvidos: 39 pedidos, R$ 6.311. Juntos, R$ 11.762.

**8. Lucro de verdade até 20/10/2026.** Somando outubro: faturamento de R$ 149.700, lucro antes da comissão de R$ 63.550, comissão de R$ 8.677 e **lucro de verdade de R$ 54.873**.

---

## 4. Como usar o painel

- **Filtros** (topo): Mês, Ano, Canal, Categoria e Região. O padrão é o ano mais recente, com todos os meses.
- **Cartões:** o valor do período, a variação contra o mesmo período do ano anterior e a tendência dos últimos 12 meses. Passe o mouse sobre um cartão para ver como o indicador é calculado.
- **Clique nas barras** dos gráficos para filtrar o painel todo. Clique de novo para limpar.
- **Botão de tema** (topo, à direita): alterna entre o modo escuro e o claro.

Para abrir localmente, basta abrir o arquivo `index.html` no navegador (precisa de internet para carregar o Chart.js).

---

## 5. Publicar no GitHub Pages

1. Crie um repositório e envie `index.html`, `README.md` e a pasta `docs/` (com a imagem do topo do README). O arquivo precisa se chamar exatamente `index.html` e ficar na raiz.
2. Em **Settings → Pages**, em "Build and deployment", escolha **Deploy from a branch**, a branch **main** e a pasta **/ (root)**, e salve.
3. Depois de 1 a 2 minutos, o painel fica em `https://<usuario>.github.io/<repositorio>/`.

---

## 6. Limitações e próximos passos

- **Dados fictícios:** os dados embutidos no `index.html` são fictícios, por isso o repositório pode ser público. Se você adaptar o painel para dados reais, não publique o arquivo em um repositório público, porque qualquer pessoa conseguiria ver todos os pedidos.
- **Dados fixos:** não há botão de atualizar. Quando entrarem pedidos novos, é preciso gerar o `index.html` de novo com os dados atualizados e enviar para o repositório. Uma automação (um script em Python lendo a planilha, com GitHub Actions rodando todo dia) é o próximo passo natural.
- **Comissão do Marketplace:** o painel mostra a margem **antes** dos 15% de comissão. A regra só foi aplicada nas análises acima. Incluí-la no painel é um próximo passo.
- **"Lucro" é margem bruta:** só desconta o custo do produto. Frete, impostos e marketing não estão na planilha.
- **Mês parcial:** outubro/2026 vai só até o dia 20, então a linha de tendência e o "mês mais recente" devem ser lidos com cuidado.
