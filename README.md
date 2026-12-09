# Controle de Demandas

App simples, bonito e rápido para controlar as demandas da agência: quem faz o quê, para qual cliente e até quando.

**Sem instalação, sem servidor, sem login.** É só abrir o `index.html` ou publicar no GitHub Pages.

---

## O que ele faz

- **Quadro (Kanban)**: A fazer → Em produção → Aprovação do cliente → Concluído. Dá pra arrastar e soltar os cards.
- **Lista**: tabela ordenável, com checkbox para concluir e troca de status direto na linha.
- **Calendário**: mostra as demandas pelo prazo. Clicar em um dia cria uma demanda com aquele prazo.
- **Painel do topo**: Atrasadas, Vencem hoje, Aguardando aprovação e Concluídas na semana. Clicar em um deles filtra as demandas.
- **Demandas recorrentes**: marque "Toda semana" ou "Todo mês". Ao concluir, a próxima é criada sozinha, com o prazo seguinte.
- **Checklist** dentro de cada demanda, com barra de progresso.
- **Clientes com cor** (filtro na barra lateral) e **equipe** (avatar com iniciais).
- **Busca e filtros** por responsável, tipo e prioridade.
- **Salvamento automático**, com opção de **desfazer** ao excluir.
- **Modo escuro** e layout **responsivo** para celular.

## Como usar

1. Abra o `index.html` no navegador (duplo clique).
2. Na primeira vez aparecem dados de exemplo. Para começar do zero, vá em **Configurações → Dados → Apagar tudo**.
3. Cadastre seus clientes e sua equipe em **Configurações**.
4. Crie demandas pelo botão **Nova demanda**, pela tecla `N` ou pelo **+ Adicionar** no fim de cada coluna.

### Atalhos

| Tecla | Ação |
|---|---|
| `N` | Nova demanda |
| `/` | Buscar |
| `1` `2` `3` | Quadro, Lista, Calendário |
| `Esc` | Fechar painel |
| `Enter` | Criar ou adicionar item do checklist |

## Publicar online (GitHub Pages, grátis)

1. No GitHub, abra o repositório e vá em **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**. Em **Branch**, selecione `main` e a pasta `/ (root)`, depois clique em **Save**.
3. Em 1 ou 2 minutos o app fica disponível em `https://wolfprofissional.github.io/controle-de-demandas/`.

## Onde ficam os dados? (importante)

Os dados ficam salvos **no navegador de quem usa** (localStorage). Isso quer dizer que:

- cada computador ou navegador tem os próprios dados;
- limpar os dados do navegador apaga as demandas.

Por isso, use **Configurações → Dados → Exportar backup** de vez em quando. O mesmo arquivo serve para levar as demandas para outro computador (**Importar backup**).

> Quer que a equipe inteira veja as mesmas demandas em tempo real? O próximo passo é ligar o app a um banco de dados online (por exemplo, Supabase ou Firebase). A estrutura do código já está separada para isso.

## Estrutura

```
index.html   → estrutura da página
styles.css   → visual (tema claro e escuro)
app.js       → lógica: dados, quadro, lista, calendário, edição, configurações
PROMPT.md    → o prompt usado para criar o app (reutilize para evoluir)
```

Zero dependências: HTML, CSS e JavaScript puro.
