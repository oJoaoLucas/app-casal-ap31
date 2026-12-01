<div align="center">

# N&J AP31

**Um app só pra vida a dois: agenda, recados, treino, dinheiro, casa, cozinha, desejos, filmes e viagens,<br/>
com os módulos ligados entre si. Feito sob medida pra mim e pra minha namorada.**

![React](https://img.shields.io/badge/React-20232a?logo=react&logoColor=61dafb) ![Vite](https://img.shields.io/badge/Vite-646cff?logo=vite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ecf8e?logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-5a0fc8?logo=pwa&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-d97757?logo=anthropic&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)

</div>

> Aqui ficam só documentação e imagens.
> O código fica em repositório privado, e todos os prints vêm de uma cópia local com **dados de exemplo** (o casal "João e Marina" é fictício). Nenhum dado real aparece.

---

## Em números

| | |
|---|---|
| **11** | áreas no app, mais assistente com IA e integração com a casa |
| **~215** | rotas da API, numa única função |
| **~69** | tabelas no banco, todas com RLS ligado |
| **~520** | testes automatizados (regras e API contra Postgres de verdade) |
| **1.324** | exercícios no Treino, com animação e nome em português |
| **~28** | tipos de aviso no celular, cada um liga e desliga |
| **~70%** | menos chamadas automáticas depois da otimização de CPU |
| **38** | commits, de 25/10 a 04/11/2026 |

<sub>Números do repositório do app (contagem de rotas, tabelas e commits) e do relatório do projeto.</sub>

---

## O problema

A vida de um casal fica espalhada: agenda num app, divisão de contas numa planilha, lista de mercado no WhatsApp, treino em outro app, filmes "pra ver depois" num bloco de notas, garantia da geladeira numa gaveta.

Antes de escrever código, estudei apps open source bons de cada área. A conclusão foi que instalar o melhor de cada um vira um zoológico: vários logins, vários bancos, vários visuais e **nada conversando com nada**. A compra do mercado não vira gasto, a manutenção da casa não aparece na agenda.

O N&J AP31 junta tudo num lugar só, em que uma coisa puxa a outra.

## Como os módulos se ligam

<p align="center">
  <img src="assets/diagramas/modulos.webp" alt="Diagrama de como os módulos do app conversam" width="100%" />
</p>

| Antes (apps separados) | No AP31 |
|---|---|
| Lista de mercado num app, gastos em outro | Marca o item e **fecha a compra**: vira gasto no envelope Mercado e os itens vão pra despensa |
| Agenda que não sabe de nada | Conta que vence, manutenção da casa, estreia de série, voo da viagem e prazo do Kanban **caem sozinhos na agenda**, na cor do módulo |
| "Quem paga o quê" na planilha | **Divisão proporcional à renda**, ao centavo, com o acerto entre os dois |
| Treino num app, dieta em outro | O cardápio da semana mostra kcal e proteína **contra a meta do Treino** |
| Casa "inteligente" isolada | O **Home Assistant** avisa "máquina terminou" e cria a tarefa na Casa |
| Escrever em formulário | **Assistente com IA**: escreve "gastei 50 no mercado, meio a meio" e o app monta o cartão pra confirmar |

---

## O app

PWA instalado na Tela de Início do celular, com login por Face ID. No computador, menu lateral e duas colunas.

### Início, Agenda e Recados

<table>
  <tr>
    <td width="33%"><img src="assets/telas/inicio.webp" alt="Tela inicial" /></td>
    <td width="33%"><img src="assets/telas/agenda.webp" alt="Agenda" /></td>
    <td width="33%"><img src="assets/telas/recados.webp" alt="Recados" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Início: recado, hoje, contadores e o que rolou</sub></td>
    <td align="center"><sub>Agenda: os módulos jogam as datas aqui</sub></td>
    <td align="center"><sub>Recados com validade e "li o recado"</sub></td>
  </tr>
</table>

- **Início:** recado do outro, agenda do dia, contadores, semana de treino, "neste dia", "o que rolou" e clima. Cada módulo injeta o próprio card, e tudo chega numa chamada só à API.
- **Agenda:** mês, semana, dia e lista; evento do casal ou de cada um, com opção "só eu vejo"; repetição com "tirar só este dia"; feriados com emenda; arrastar muda o dia.
- **Recados:** bilhete em bolha, urgente, validade ("some em 3 h") e quem leu.

### Treino

<table>
  <tr>
    <td width="33%"><img src="assets/telas/treino.webp" alt="Treino do dia" /></td>
    <td width="33%"><img src="assets/telas/treino-andamento.webp" alt="Treino em andamento" /></td>
    <td width="33%"><img src="assets/telas/montar-treino.webp" alt="Montar treino" /></td>
  </tr>
  <tr>
    <td align="center"><sub>"Hoje" e um botão Começar</sub></td>
    <td align="center"><sub>Um exercício por vez, peso e repetições já preenchidos</sub></td>
    <td align="center"><sub>Montar treino do zero numa tela</sub></td>
  </tr>
</table>

Um app de academia dentro do app: plano semanal, treino guiado, progressão de carga, medidas do corpo e resumo do mês. A tela foi **simplificada depois de um "tá confuso"** de quem usa: só "Hoje" e um botão grande, descanso automático.

<table>
  <tr>
    <td width="50%"><img src="assets/telas/desafios.webp" alt="Desafios do casal" /></td>
    <td width="50%"><img src="assets/telas/retrospectiva.webp" alt="Retrospectiva do ano" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Desafios e placar do mês</sub></td>
    <td align="center"><sub>Retrospectiva: cada módulo soma o seu bloco</sub></td>
  </tr>
</table>

### Dinheiro e Kanban

<table>
  <tr>
    <td width="50%"><img src="assets/telas/dinheiro.webp" alt="Dinheiro" /></td>
    <td width="50%"><img src="assets/telas/kanban.webp" alt="Kanban" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Envelopes, divisão pela renda e acerto entre os dois</sub></td>
    <td align="center"><sub>Quadro com colunas, responsável, prazo e custo</sub></td>
  </tr>
</table>

- **Dinheiro:** renda do casal e divisão proporcional, meio a meio ou pessoal; envelopes, contas fixas, assinaturas e metas; acerto ao centavo; importa extrato CSV/OFX com regras de categoria que aprendem. Recebe o gasto de todos os outros módulos sem duplicar.
- **Kanban:** arrastar e soltar no mouse e no toque, sem biblioteca; cartão com checklist, etiquetas e custo que vira gasto; 6 modelos prontos (mudança, viagem, reforma e outros).

### Casa e Cozinha

<table>
  <tr>
    <td width="33%"><img src="assets/telas/casa.webp" alt="Casa" /></td>
    <td width="33%"><img src="assets/telas/cozinha-receitas.webp" alt="Receitas" /></td>
    <td width="33%"><img src="assets/telas/mercado.webp" alt="Lista de mercado" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Tarefas em rodízio com placar</sub></td>
    <td align="center"><sub>Receitas com kcal e proteína</sub></td>
    <td align="center"><sub>Lista de mercado ao vivo para os dois</sub></td>
  </tr>
</table>

- **Casa:** tarefas recorrentes em rodízio com peso e placar, manutenções "a cada X meses", garantias com aviso 30 e 7 dias antes do fim e inventário por cômodo.
- **Cozinha:** receitas (importa por link), cardápio da semana contra a meta do Treino, lista de mercado gerada e **ao vivo**, despensa com validade e modo cozinhando, um passo por vez.

### Desejos, Assistidos e Viagens

<table>
  <tr>
    <td width="33%"><img src="assets/telas/desejos.webp" alt="Desejos" /></td>
    <td width="33%"><img src="assets/telas/assistidos.webp" alt="Assistidos" /></td>
    <td width="33%"><img src="assets/telas/viagem.webp" alt="Viagem" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Listas de desejos com reserva escondida</sub></td>
    <td align="center"><sub>Filmes, séries, livros, jogos e animes</sub></td>
    <td align="center"><sub>Roteiro por dia, mala e orçamento</sub></td>
  </tr>
</table>

- **Desejos:** lista de cada um e chá de casa nova. Quem é dono da lista nunca descobre quem reservou o quê, nem pela API.
- **Assistidos:** séries por episódio, nota de cada um e "a gente concorda?", e o sorteio "o que a gente vê hoje?" por tempo, gênero e onde passa.
- **Viagens:** mapa de lugares, roteiro, reservas, mala com modelos, orçamento com câmbio do dia (o gasto vai pro Dinheiro) e "um dia vamos", que vira meta no Dinheiro.

### Organização e assistente com IA

<table>
  <tr>
    <td width="50%"><img src="assets/telas/organizacao.webp" alt="Organização" /></td>
    <td width="50%"><img src="assets/telas/novo-assistente.webp" alt="Atalhos e assistente" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Notas, listas, documentos e contatos</sub></td>
    <td align="center"><sub>Novo: atalhos e assistente com IA</sub></td>
  </tr>
</table>

O assistente entende frases do dia a dia ("jantar com o pessoal sexta 20h", "gastei 50 no mercado, meio a meio") e monta um cartão com a ação. **A IA nunca grava sozinha:** só cria depois do "Criar", pelas mesmas rotas do resto do app, e há limite de pedidos por hora. Senha nunca fica no app.

### No computador

<table>
  <tr>
    <td width="50%"><img src="assets/desktop/inicio.webp" alt="Início no computador" /></td>
    <td width="50%"><img src="assets/desktop/agenda.webp" alt="Agenda no computador" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Início em duas colunas</sub></td>
    <td align="center"><sub>Agenda</sub></td>
  </tr>
</table>

<p align="center">
  <img src="assets/desktop/kanban.webp" alt="Kanban no computador" width="60%" /><br/>
  <sub>Kanban</sub>
</p>

### Avisos e casa inteligente

- Sino com não lidos e **push no celular** por tipo, com botão "Mandar teste" que diz quantos aparelhos receberam.
- Avisos diários às 9h no fuso do casal, sem repetir.
- **Home Assistant:** um evento da casa vira aviso nos dois celulares e, se pedir, tarefa na Casa.

---

## Como funciona

<p align="center">
  <img src="assets/diagramas/arquitetura.webp" alt="Arquitetura do app" width="100%" />
</p>

- **Cada módulo é um arquivo** que exporta a mesma forma: rotas, e opcionalmente `agenda()` (o que tem data), `inicio()` (o card no Início), `tick()` (roda a cada minuto), `retro()` (bloco da retrospectiva) e `servicos` (funções que outros módulos chamam).
- **Um integrador** junta todos os módulos e acusa erro se duas rotas colidirem.
- Um módulo chama outro sempre de forma defensiva, então dá pra construir um sem o outro existir.
- **Nunca duplica:** todo lançamento vindo de outro módulo leva uma origem com índice único no banco, então reenviar ou reimportar é seguro.
- **Regra de negócio mora num lugar só:** uma pasta de funções puras é usada pela API e pela tela, com testes que rodam em milissegundos. A tela e o lembrete nunca discordam.
- **Agendador no banco:** `pg_cron` chama a API a cada minuto pra avisos e vencimentos.

<details>
<summary><b>Um pedaço do código</b>: dividir uma conta pela renda sem sobrar 1 centavo</summary>

```js
// Valores em centavos inteiros. Cada parte recebe o piso da sua fatia e os centavos
// que sobraram vão, um a um, pra quem tem o maior resto: a soma bate sempre.
export function dividir(totalCentavos, pesos) {
  const soma = pesos.reduce((a, b) => a + b, 0);
  const partes = pesos.map((p) => {
    const exato = (totalCentavos * p) / soma;
    return { valor: Math.floor(exato), resto: exato - Math.floor(exato) };
  });
  let faltam = totalCentavos - partes.reduce((a, p) => a + p.valor, 0);
  [...partes].sort((a, b) => b.resto - a.resto).forEach((p) => {
    if (faltam-- > 0) p.valor += 1;
  });
  return partes.map((p) => p.valor);
}
// "Meio a meio" e "só meu" são só pesos diferentes na mesma função.
```

<sub>Trecho simplificado.</sub>
</details>

<details>
<summary><b>Um pedaço do código</b>: lançamento que não duplica, venha de onde vier</summary>

```js
// Todo gasto que chega de outro módulo (mercado, viagem, Kanban) carrega a origem.
// Um índice único em (casal, módulo, id da origem) faz o reenvio ser inofensivo.
async function lancarGasto({ casal, valor, descricao, envelope, origem }) {
  const linha = await banco.um(
    `insert into lancamentos (casal_id, valor, descricao, envelope, origem_modulo, origem_id)
     values ($1, $2, $3, $4, $5, $6)
     on conflict do nothing
     returning id`,
    [casal.id, valor, descricao, envelope, origem.modulo, origem.id],
  );
  return linha; // null se já existia: quem chamou trata como "já lançado"
}
```

<sub>Trecho simplificado.</sub>
</details>

## Stack

| Camada | O que usa |
|---|---|
| Front | React 19, Vite, React Router, Zustand, FullCalendar, Leaflet, service worker (PWA) |
| API | Node 22 sem framework, uma função serverless na Vercel (região de São Paulo) |
| Banco | PostgreSQL no Supabase, RLS em todas as tabelas, schema idempotente com um arquivo por módulo |
| Login | Passkey (Face ID) com WebAuthn, sem senha |
| Notificações | Web Push (VAPID) |
| Agendador | `pg_cron` + `pg_net` chamando a API a cada minuto |
| IA | Claude Haiku, saída estruturada, nunca grava sozinha |
| Dados abertos | feriados, clima, câmbio, filmes, séries, livros e animes de fontes gratuitas |
| Casa | Home Assistant, por chamada autenticada com chave |
| Testes | Vitest nas regras e `node --test` contra Postgres local de verdade |

## Cuidados

- **Sem senha:** login por passkey (Face ID), presa ao domínio do app.
- **RLS ligado em todas as tabelas**, e só o servidor fala com o banco.
- **Privado de verdade:** evento "só eu vejo" e reserva de presente escondida são filtrados **na API**, não só na tela.
- **Chaves de acesso sem login** (Home Assistant) ficam só como hash no banco, uma por função, com limite de chamadas por hora.
- **A IA não grava nada sozinha** e tem limite de uso.
- Os prints deste repositório usam dados de exemplo; o app em uso guarda dados reais do casal e não é público.

## Desafios que valeram a pena

- **Partir de um app open source sem herdar a cara dele:** o fork é base de código, não de visual. Mantive o que tem lógica e teste (login, sync, push, treino) e troquei cores, cantos e layout, ligando os tokens novos aos nomes antigos de CSS.
- **Datas que não pulam de dia:** "jantar sexta 19h" é hora de parede, não um instante. A data local fica como texto no fuso do casal e só vira instante na hora de agendar o aviso.
- **Notificação que "estava ligada" e não chegava:** o app passou a recadastrar o aparelho toda vez que abre.
- **Cota grátis de CPU:** atualização automática demais. Mercado a cada 15 s, telas a cada 60 s, nada com o app em segundo plano: cerca de 70% menos chamadas.
- **Primeiro acesso pesado:** telas pesadas em carregamento sob demanda; o pacote principal caiu de 1,8 MB para 537 KB.
- **Testar contra banco de verdade:** pega CHECK, `on conflict`, tipos de data e RLS que mock esconde.

## Créditos e licença

O N&J AP31 é **derivado do N&J GYM, que vem do [openGym](https://github.com/oJoaoLucas/nj-gym)**, de Duarte Santos, licenciado sob **GNU AGPL v3**. O app herda essa licença (AGPL v3 ou posterior), e o repositório do código mantém o texto da licença e os avisos de terceiros.

Outros materiais de terceiros usados no app, cada um sob a própria licença:

- **MuscleMap**, de Melih Colpan (MIT): geometria dos diagramas de músculos.
- **hasaneyldrm/exercises-dataset**: nomes, instruções, imagens e animações dos exercícios. Não são cobertos pela AGPL do openGym e seguem os termos do próprio dataset.

Este repositório de apresentação contém apenas texto e imagens próprias (prints de dados de exemplo e diagramas), sem código do app.

---

<div align="center">

Feito por **João Lucas**

</div>
