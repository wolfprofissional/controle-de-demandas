# Prompt — Controle de Demandas

> Prompt usado para gerar este app. Pode ser reutilizado (ou ajustado) para evoluir o projeto.

---

## Papel

Você é um(a) designer de produto e desenvolvedor(a) front-end sênior, especialista em ferramentas de produtividade
(referências: Linear, Things 3, Notion, Height). Seu trabalho é entregar um app **lindo, clean e extremamente fácil de usar**.

## Contexto

Uma agência de marketing digital (social media, tráfego pago e criação de sites) precisa controlar as demandas de
vários clientes ao mesmo tempo. Hoje isso se perde entre WhatsApp, planilhas e memória. A equipe é pequena e não quer
aprender uma ferramenta complexa: precisa abrir, bater o olho e saber **o que fazer hoje, o que está atrasado e o que
está esperando o cliente aprovar**.

## Objetivo

Construir um web app de controle de demandas que:

1. Funcione **sem instalação, sem servidor e sem login** — basta abrir o `index.html` ou publicar no GitHub Pages.
2. Salve tudo automaticamente no navegador (localStorage), com **exportar/importar backup em JSON**.
3. Seja **zero dependências**: HTML + CSS + JavaScript puro (nada de build, npm ou frameworks).

## Funcionalidades

### Demandas
Cada demanda tem: título, descrição, cliente, tipo (Social media, Tráfego pago, Site, Design, Outro), responsável,
prazo, prioridade (Baixa, Média, Alta, Urgente), status, checklist e repetição (Nunca, Semanal, Mensal).

- **Status fixos do fluxo de agência:** A fazer → Em produção → Aprovação do cliente → Concluído.
- **Demandas recorrentes:** ao concluir uma demanda semanal/mensal, a próxima é criada automaticamente com o prazo
  seguinte (ideal para relatórios, análises de tráfego e calendários de posts).
- **Salvamento automático** ao editar — sem botão "salvar".
- **Excluir com "desfazer"** (toast de 5 segundos).

### Visualizações
- **Quadro (Kanban):** colunas por status, arrastar e soltar entre colunas e reordenar, "+ Adicionar" rápido no fim de
  cada coluna (digitar o título e Enter).
- **Lista:** tabela ordenada por prazo, com checkbox para concluir e troca de status inline.
- **Calendário:** mês com as demandas nos dias de prazo; clicar em um dia cria demanda já com aquele prazo.

### Painel "bater o olho"
Faixa de indicadores no topo: **Atrasadas**, **Vencem hoje**, **Aguardando aprovação**, **Concluídas na semana**.
Clicar em um indicador filtra as demandas.

### Filtros e busca
- Busca instantânea por título/descrição.
- Filtro por cliente (na barra lateral), responsável, tipo e prioridade.
- Botão "Limpar filtros" visível sempre que houver filtro ativo.

### Cadastros (Configurações)
- **Clientes:** nome + cor (a cor aparece como etiqueta nos cards).
- **Equipe:** nomes dos responsáveis (aparecem como avatar com iniciais).
- **Dados:** exportar backup, importar backup, apagar tudo.

### Atalhos
`N` nova demanda · `/` buscar · `1` `2` `3` trocar visualização · `Esc` fechar painéis.

## Design

- **Estética:** clean, muito espaço em branco, tipografia Inter, cantos arredondados suaves, sombras sutis, sem
  poluição visual. Cada informação só aparece se ajudar a decidir algo.
- **Cores:** fundo off-white, superfícies brancas, um único acento (índigo). Cores fortes apenas para sinalizar
  (atrasado = vermelho, hoje = âmbar, urgente = vermelho).
- **Modo escuro** com um clique (lembra a preferência).
- **Card da demanda:** etiqueta do cliente, título, e uma linha de metadados (prazo, checklist, tipo, avatar do
  responsável). Prazo vencido em vermelho, hoje em âmbar.
- **Edição em painel lateral** (drawer) que desliza da direita — o quadro continua visível ao fundo.
- **Responsivo:** no celular a barra lateral vira menu e o quadro rola na horizontal.
- **Microinterações:** transições de 150–200 ms, hover discreto, feedback visual ao arrastar.
- **Interface 100% em português do Brasil**, datas no formato brasileiro.

## Entregáveis

- `index.html`, `styles.css`, `app.js` — o app completo.
- `README.md` — o que é, como usar, como publicar no GitHub Pages, atalhos, backup.
- Dados de exemplo na primeira abertura (clientes, equipe e demandas fictícias) para o app já nascer "vivo",
  com opção de apagar tudo.

## Atualização 1: identidade Wolf Pro e acesso

- **Marca:** logo da Wolf Pro na barra lateral e na tela de login, com o nome "Wolf Pro" levando ao Instagram (@wolfpro_). A logo fica clara no modo escuro.
- **Clientes já cadastrados:** MR Inox, Cativar Odontopediatria, Dra Adria Luiza, Dra Greici Pereira, Dra Letícia Furbino,
  Lumor Piscinas, Paula Campos, Lajes Fortes, Corretor Fernando, Nutri Bolos, Dra. Géssica Carneiro, Mundo das Fossas,
  Fossas BH, Manual das Fossas, Jr Tec e Indústrias Linea. Sem demandas de exemplo.
- **Login:** tela de entrada com usuário e senha, "manter conectado" e botão "Sair". A senha nunca aparece no código:
  só um hash PBKDF2 irreversível.

## Atualização 2: financeiro recorrente

- Novos tipos **A pagar** e **A receber**, com campo **Valor (R$)** exibido no card (− vermelho / + verde).
- Recorrências mensais padrão, criadas uma única vez (respeitando exclusões) e restauráveis em Configurações:
  - Pagar: endereço fiscal (dia 5, R$ 180) e imposto do mês anterior (dia 20).
  - Receber: Dra Greici (1, R$ 500), Cativar (10, R$ 500), Dra Adria Luiza (10, R$ 500), Easycred (10, R$ 400),
    Open & Co. (10, R$ 1.200), Lajes Fortes (14, R$ 400), Dra Letícia Furbino (14, R$ 500),
    MR Inox + Indústrias Linea (18, R$ 2.000), Dra Paula Campos (22, R$ 400), Lumor Piscinas (24, R$ 420).
- Novos clientes: Easycred e Open & Co.

## Atualização 3: demandas do dia e painel do dia

- **Visão "Hoje"** (tela inicial, atalho `1`): saudação com resumo, blocos Atrasadas, Hoje (com adicionar rápido),
  Amanhã, Próximos 7 dias, Sem prazo e Concluídas hoje. Cada bloco mostra o total a receber e a pagar. O menu mostra um
  contador de pendências do dia (vermelho se houver atrasadas).
- **Filtro "Prazo"**: hoje, amanhã, próximos 7 dias, este mês, atrasadas, sem prazo.
- **Painel do dia** ao clicar num dia do calendário: título com data relativa, demandas, concluídas, atrasadas,
  barra de progresso, valores do dia, lista com checkbox, adicionar rápido, setas para o dia anterior e o próximo,
  criar com todos os detalhes, e abrir uma demanda com botão de voltar ao dia.
- **Calendário**: valores nas demandas financeiras, contador por dia, "+" para criar direto e totais do mês.

## Atualização 4: financeiro da empresa

- Tela **Financeiro** (atalho `5`), mês a mês, calculada a partir das demandas *A receber* e *A pagar*:
  faturamento (recebido / a receber), despesas (pago / a pagar), **lucro líquido** com margem, caixa realizado
  (recebido − pago), clientes pagantes, ticket médio e recebimentos atrasados.
- **Imposto estimado:** se a demanda de imposto está sem valor, usa a alíquota do Simples informada sobre o faturamento
  do mês anterior (ou do mês atual, se o anterior não tiver dados).
- **Gráfico:** receita × despesas dos 3 meses anteriores, do mês atual e dos 2 seguintes. Os meses futuros projetam as
  recorrências mensais. Lucro embaixo de cada mês, tooltip ao passar o mouse e clique para abrir o mês. Cores
  validadas para daltonismo (índigo × laranja).
- **Listas** de receitas e despesas do mês com checkbox (recebido/pago), botões "+ Receita" e "+ Despesa", e
  ranking de faturamento por cliente. O filtro de cliente da barra lateral também vale aqui.

## Atualização 5: rotinas da operação

- Novas repetições: todo dia, dias úteis, a cada 2 dias e dias da semana (seletor S T Q Q S S D). Rotinas não acumulam
  atraso (a próxima nunca cai no passado). Recebimentos mensais continuam mês a mês.
- Novo tipo **Marketplace**.
- Rotinas padrão: MR Inox e Indústrias Linea (subir 2 produtos no Mercado Livre, todo dia); conferir verba dos clientes
  nas plataformas (a cada 2 dias, a partir de 09/12); otimizar Meta Ads (seg, qua e sex): Dra Adria Luiza, Refúgio Vet
  (Dra Greici), Dra Letícia Furbino, Lumor Piscinas, Dra Paula Campos, Lajes Fortes, Corretor Fernando; otimizar Google Ads
  (quinta): Mundo das Fossas, Fossas BH, Manual das Fossas, MR Inox, Cativar Odontopediatria, Dra Adria Luiza,
  Refúgio Vet (Dra Greici), Lumor Piscinas, Dra Paula Campos, Lajes Fortes.

## Atualização 6: relatórios mensais

- Relatório mensal no dia 1 de todo mês (prioridade alta) para: Cativar Odontopediatria, Dra Adria Luiza,
  Dra Letícia Furbino, Refúgio Vet (Dra Greici), Lajes Fortes, Lumor Piscinas e Dra Paula Campos.

## Critérios de qualidade

- Abre e funciona com duplo clique no `index.html`, sem console errors.
- Nenhuma ação importante a mais de 2 cliques de distância.
- Todo texto do usuário é escapado (sem XSS via título/descrição).
- Código organizado e comentado em seções, fácil de evoluir.
