# Agendador de Lives — Weighted Interval Scheduling

**Disciplina:** Projeto de Algoritmos 2026.2
**Grupo:** G45
**Assunto:** Programação Dinâmica

## Vídeo de apresentação

[![Vídeo de apresentação no YouTube](docs/screenshots/capa-do-video.png)](https://youtu.be/A_u8fxeK5MQ)

[Assistir no YouTube](https://youtu.be/A_u8fxeK5MQ) — 6 min 23 s, gravado na interface do projeto. Uma cópia do vídeo fica em [`docs/apresentacao.mp4`](docs/apresentacao.mp4).

| Tempo | Conteúdo |
|---|---|
| [0:00](https://youtu.be/A_u8fxeK5MQ) | Apresentação, tema e o problema: um streamer que precisa escolher, entre várias lives possíveis no dia, as que não se sobrepõem e rendem a maior audiência |
| [0:57](https://youtu.be/A_u8fxeK5MQ?t=57) | Exemplo "O guloso falha": uma live longa de valor 10 contra quatro curtas de valor 3 no mesmo horário |
| [1:19](https://youtu.be/A_u8fxeK5MQ?t=79) | Otimizar agenda: a PD escolhe as quatro curtas e chega a 12 |
| [1:36](https://youtu.be/A_u8fxeK5MQ?t=96) | Linha do tempo e tabela da PD no passo a passo: o preenchimento de `M[j]` e a reconstrução de trás para frente |
| [2:13](https://youtu.be/A_u8fxeK5MQ?t=133) | PD × guloso: 12 contra 10, porque o guloso pega primeiro a live de maior valor e bloqueia as outras |
| [2:47](https://youtu.be/A_u8fxeK5MQ?t=167) | Exemplo pequeno, de 6 tarefas: a PD escolhe A, C, D e F (15) e o guloso fica com 10 |
| [3:59](https://youtu.be/A_u8fxeK5MQ?t=239) | Exemplo grande, com 1000 tarefas aleatórias: 40 escolhidas, 2.996 contra 1.614 do guloso |
| [5:10](https://youtu.be/A_u8fxeK5MQ?t=310) | Importação de um arquivo `.json` com a agenda de lives do streamer: 5 de 7 lives escolhidas, 33 contra 29 do guloso |
| [6:03](https://youtu.be/A_u8fxeK5MQ?t=363) | `npm test`: os 94 testes passam |

## Integrantes

| Nome | Matrícula |
|---|---|
| Matheus Lemes Amaral | 241031852 |
| Marcos Vinícius Lima Bezerra | 211062698 |

## Sobre

Cada live (ou tarefa) tem um horário de início, um horário de fim e um valor (audiência, cachê, prioridade). Não dá para fazer duas ao mesmo tempo. O agendador usa Programação Dinâmica para escolher o conjunto de lives **sem sobreposição** que rende o **maior valor total**.

## Stack

- HTML + CSS + JavaScript puro (módulos ES), sem dependências e sem build
- [Node.js](https://nodejs.org/) 20 ou mais novo, só para servir a página e rodar os testes

## Screenshots

| Tarefas (exemplo das lives carregado) | Agenda otimizada |
|---|---|
| ![Tarefas](docs/screenshots/tarefas.png) | ![Agenda otimizada](docs/screenshots/agenda-otimizada.png) |

| Linha do tempo e tabela da PD, no meio do passo a passo | PD × guloso |
|---|---|
| ![Passo a passo da PD](docs/screenshots/passo-a-passo.png) | ![PD × guloso](docs/screenshots/pd-x-guloso.png) |

## Como instalar e rodar

1. Instale o [Node.js](https://nodejs.org/) 20 ou mais novo e confira com `node -v`. Não há `npm install`: o projeto não tem dependências.
2. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/projeto-de-algoritmos-2026/G45_Programacao_Dinamica_PA_26.2.git
   cd G45_Programacao_Dinamica_PA_26.2
   ```

3. Suba o servidor local:

   ```bash
   npm start
   ```

4. Abra http://localhost:8000 no navegador. (Para usar outra porta: `PORT=3000 npm start`.)

Para rodar os testes, veja [Testes](#testes).

## Como usar

1. Cadastre as tarefas no formulário (nome, início, fim e valor) ou escolha um exemplo pronto e clique em **Carregar exemplo** (veja [Exemplos](#exemplos)), ou use **Importar arquivo** (`.json` ou `.csv`, formato abaixo). Cada tarefa da lista pode ser editada ou removida.
2. Clique em **Otimizar agenda**.
3. A tela mostra o valor total, as tarefas escolhidas em ordem cronológica e as que ficaram de fora. Se a lista mudar depois disso, o resultado fica marcado como desatualizado até otimizar de novo.

4. Em **Como a PD chegou nisso**, a linha do tempo mostra cada tarefa como uma barra no seu horário (escolhidas em destaque, as que ficaram de fora tracejadas) e a tabela da PD mostra `j`, a tarefa, `p(j)`, os dois lados do max (pegar e pular), `M[j]` e se a tarefa entrou na agenda. Os botões **Do início**, **Anterior**, **Próximo** e **Reproduzir** preenchem `M[j]` uma linha por vez e depois refazem a volta de `j = n` até 0, com a conta de cada etapa escrita por extenso. Com mais de 60 tarefas, essa parte fica oculta para a página não pesar.
5. Em **PD × guloso**, o resultado da PD aparece ao lado do guloso que pega primeiro a tarefa de maior valor. No exemplo das lives, o guloso fica com 29 e a PD com 33.

Entradas inválidas (fim antes do início, valor negativo, campo vazio, arquivo com erro) aparecem como mensagens logo abaixo do formulário ou dos botões de arquivo, sem apagar o que já estava na lista.

## Exemplos

Ficam em `exemplos/` e aparecem no seletor da interface (a lista vem de `exemplos/indice.json`). Todos podem ser abertos também pelo **Importar arquivo**.

| Arquivo | O que é | PD | Guloso |
|---|---|---|---|
| `lives-streamer.json` | 7 lives de um streamer; valor = audiência esperada (mil) | 33 | 29 |
| `freelancer.json` | 11 trabalhos avulsos; valor = pagamento (R$) | 1.100 | 1.060 |
| `pequeno-a-mao.json` | 6 tarefas (A a F) para montar a tabela no quadro: `M = 0, 4, 7, 7, 12, 12, 15` | 15 | 10 |
| `guloso-falha.json` | uma live longa (10) contra quatro curtas (3 cada) no mesmo horário | 12 | 10 |
| `grande-1000.json` | 1000 tarefas aleatórias, para mostrar que roda rápido | 2.996 | 1.614 |

O exemplo grande é gerado com semente fixa por `npm run gerar-exemplo-grande`; os testes conferem que o arquivo versionado é igual ao que o script produz. Depois de otimizar, a tela mostra quanto tempo o cálculo levou.

## Testes

```bash
npm test
```

Roda todos os testes de `tests/` com o `node --test`, sem instalar nada. Eles cobrem:

- validação da entrada e leitura de JSON/CSV;
- ordenação e `p(j)`, comparados com uma busca ingênua;
- a PD e a reconstrução, com exemplos conferidos à mão;
- casos de borda: lista vazia, uma tarefa, nenhuma sobreposição, tudo sobreposto, tarefas que encostam, empates de valor e horários idênticos;
- um caso em que o guloso (pegar a de maior valor primeiro) erra e a PD acerta;
- PD × força bruta (todos os subconjuntos, `src/comparacao.js`) em 800 entradas aleatórias de até 15 tarefas.

## Estrutura

```
index.html            página principal
src/tarefa.js         modelo da tarefa, conversão de horários, validação e regra de sobreposição
src/entrada.js        leitura de tarefas de arquivos JSON e CSV
src/agendador.js      algoritmo (PD), sem nada de interface — testável sozinho
src/comparacao.js     força bruta e guloso por valor, para comparar com a PD
src/explicacao.js     linhas da tabela da PD, textos do passo a passo e escala da linha do tempo (testável sozinho)
src/visualizacao.js   desenha a linha do tempo, a tabela da PD e a comparação com o guloso
src/app.js            interface: lê as tarefas da tela e mostra o resultado
src/estilo.css        estilos
exemplos/             agendas prontas para carregar na interface
docs/                 vídeo de apresentação e screenshots do README
tests/                testes automatizados (node --test)
scripts/servidor.js   servidor local para o `npm start`
scripts/gerar-exemplo-grande.js   gera exemplos/grande-1000.json (semente fixa)
```

## Algoritmo

1. Ordena as tarefas pelo horário de término.
2. Calcula `p(j)`, a última tarefa que termina até o início da tarefa `j` (0 se não existe), com busca binária.
3. Preenche a tabela `M` de baixo para cima:

```
M[0] = 0
M[j] = max( valor(j) + M[p(j)],   pega a tarefa j
            M[j-1] )              pula a tarefa j
```

4. Reconstrói a agenda lendo `M` de trás para frente, sem recalcular a PD: a partir de `j = n`, se `valor(j) + M[p(j)] >= M[j-1]`, a tarefa `j` entra e o próximo é `p(j)`; senão, passa para `j - 1`. As escolhidas saem em ordem cronológica.

O valor máximo é `M[n]`. A ordenação e as buscas binárias custam O(n log n); a PD e a reconstrução são O(n). Há também uma versão recursiva com memoização (`calcularTabelaMemo`), só para comparação.

## Formato das tarefas

Cada tarefa tem `nome`, `inicio`, `fim` (`HH:MM`, de `00:00` a `24:00`) e `valor` (número maior ou igual a zero). Tarefas que encostam (uma termina às 15:00 e a outra começa às 15:00) **não** se sobrepõem.

JSON (`.json`): lista de tarefas ou `{ "tarefas": [...] }`.

```json
[{ "nome": "Live de lançamento", "inicio": "14:00", "fim": "15:30", "valor": 10 }]
```

CSV (`.csv`): cabeçalho `nome,inicio,fim,valor`, separador vírgula ou ponto e vírgula.

```csv
nome,inicio,fim,valor
Live de lançamento,14:00,15:30,10
```

Entradas inválidas geram mensagens indicando a tarefa e o campo com problema.
