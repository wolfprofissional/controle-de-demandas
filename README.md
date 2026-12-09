# Wolf Pro · Controle de Demandas

App simples, bonito e rápido para controlar as demandas da agência: quem faz o quê, para qual cliente e até quando.

**Sem instalação e sem servidor.** É só abrir o `index.html` ou publicar no GitHub Pages. O acesso é protegido por usuário e senha.

---

## O que ele faz

- **Hoje**: a tela inicial com o que importa no dia: atrasadas, hoje, amanhã e próximos 7 dias, com os valores a receber e a pagar de cada bloco. Dá pra concluir com um clique e adicionar demandas para hoje direto ali.
- **Quadro (Kanban)**: A fazer → Em produção → Aprovação do cliente → Concluído. Dá pra arrastar e soltar os cards.
- **Lista**: tabela ordenável, com checkbox para concluir e troca de status direto na linha.
- **Calendário**: mostra as demandas pelo prazo, com os valores e o total a receber e a pagar no mês. Clicar em um dia abre o **painel do dia**: resumo, progresso, valores, lista com checkbox, adicionar rápido, navegar entre dias e criar com todos os detalhes. O **+** no canto do dia cria uma demanda direto.
- **Painel do topo**: Atrasadas, Vencem hoje, Aguardando aprovação e Concluídas na semana. Clicar em um deles filtra as demandas.
- **Demandas recorrentes**: todo dia, dias úteis, a cada 2 dias, dias específicos da semana (ex.: seg, qua e sex), toda semana ou todo mês. Ao concluir, a próxima é criada sozinha. Rotinas não acumulam atraso: se você concluir uma diária atrasada, a próxima cai hoje ou depois.
- **Rotinas da Wolf Pro já cadastradas**: Mercado Livre (MR Inox e Indústrias Linea, todo dia), conferir verba nas plataformas (a cada 2 dias), otimização de Meta Ads (seg, qua e sex, 7 clientes), de Google Ads (toda quinta, 10 clientes) e relatório mensal no dia 1 (7 clientes).
- **Financeiro**: tipos *A pagar* e *A receber*, com campo de valor (aparece no card em vermelho ou verde).
- **Recorrências da Wolf Pro já cadastradas**: pagamentos (endereço fiscal no dia 5, imposto no dia 20) e os recebimentos mensais de cada cliente. Se excluir alguma sem querer, use **Configurações → Dados → Restaurar**.
- **Checklist** dentro de cada demanda, com barra de progresso.
- **Clientes com cor** (filtro na barra lateral) e **equipe** (avatar com iniciais).
- **Financeiro**: faturamento do mês (recebido e a receber), despesas (pago e a pagar), **lucro líquido** e margem, caixa realizado, clientes pagantes, ticket médio, recebimentos atrasados, gráfico dos últimos meses com **projeção** dos próximos (baseada nas recorrências) e faturamento por cliente. Tudo calculado a partir das demandas *A receber* e *A pagar*. Se o imposto estiver sem valor, informe a alíquota do Simples e o app estima.
- **Busca e filtros** por responsável, tipo, prioridade e **prazo** (hoje, amanhã, próximos 7 dias, este mês, atrasadas, sem prazo).
- **Salvamento automático**, com opção de **desfazer** ao excluir.
- **Modo escuro** e layout **responsivo** para celular.

## Como usar

1. Abra o `index.html` no navegador (duplo clique) ou o link do GitHub Pages.
2. Entre com o usuário e a senha da Wolf Pro.
3. Os clientes da Wolf Pro já vêm cadastrados. Cadastre a equipe em **Configurações → Equipe**.
4. Crie demandas pelo botão **Nova demanda**, pela tecla `N` ou pelo **+ Adicionar** no fim de cada coluna.

### Atalhos

| Tecla | Ação |
|---|---|
| `N` | Nova demanda |
| `/` | Buscar |
| `1` `2` `3` `4` `5` | Hoje, Quadro, Lista, Calendário, Financeiro |
| `H` | Abrir o painel de hoje |
| `Esc` | Fechar painel |
| `Enter` | Criar ou adicionar item do checklist |

## Publicar online (GitHub Pages, grátis)

1. No GitHub, abra o repositório e vá em **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**. Em **Branch**, selecione `main` e a pasta `/ (root)`, depois clique em **Save**.
3. Em 1 ou 2 minutos o app fica disponível em `https://wolfprofissional.github.io/controle-de-demandas/`.

## Acesso (login)

A senha **não fica escrita no código**. O app guarda apenas um hash PBKDF2 (310 mil iterações, irreversível) de "usuário + senha" e compara com o que é digitado.

- **Manter conectado** guarda o acesso naquele computador. Sem marcar, o acesso vale até fechar a aba.
- **Sair** fica na barra lateral.

> Importante: como o app roda inteiro no navegador, esse login serve como uma porta de entrada, não como um cofre. Para proteção de verdade, com dados compartilhados entre a equipe, o próximo passo é usar um backend com autenticação (por exemplo, Supabase).

### Trocar usuário ou senha

Com o Node.js instalado, rode no terminal (troque `USUARIO` e `SENHA`):

```bash
node -e "const c=require('crypto');const s=c.randomBytes(16).toString('hex');console.log('salt:',s);console.log('hash:',c.pbkdf2Sync(process.argv[1]+'\\n'+process.argv[2],Buffer.from(s,'hex'),310000,32,'sha256').toString('hex'))" 'USUARIO' 'SENHA'
```

Depois cole o `salt` e o `hash` em `AUTH`, no início do `app.js`, e cole o mesmo `hash` no `<head>` do `index.html`.

## Onde ficam os dados? (importante)

Os dados ficam salvos **no navegador de quem usa** (localStorage). Isso quer dizer que:

- cada computador ou navegador tem os próprios dados;
- limpar os dados do navegador apaga as demandas.

Por isso, use **Configurações → Dados → Exportar backup** de vez em quando. O mesmo arquivo serve para levar as demandas para outro computador (**Importar backup**).

> Quer que a equipe inteira veja as mesmas demandas em tempo real? O próximo passo é ligar o app a um banco de dados online (por exemplo, Supabase ou Firebase). A estrutura do código já está separada para isso.

## Estrutura

```
index.html   → estrutura da página (inclui a tela de login)
assets/      → logo e ícone da Wolf Pro
styles.css   → visual (tema claro e escuro)
app.js       → lógica: dados, quadro, lista, calendário, edição, configurações
PROMPT.md    → o prompt usado para criar o app (reutilize para evoluir)
```

Zero dependências: HTML, CSS e JavaScript puro.
