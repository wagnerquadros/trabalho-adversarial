# Laço adversarial sobre o Jev IDS

Trabalho 2 da disciplina Engenharia de Software Adversarial (Unipampa). É o protótipo do sistema adversarial proposto no [Trabalho 1](trabalho1/README.md).

Este README resume o trabalho. Duas páginas HTML trazem a explicação visual.

| Página                                       | O que mostra                                                                                                                                                                 | Abrir                                                                                                                                    |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| [`docs/relatorio.html`](docs/relatorio.html) | o relatório completo do Trabalho 2: regras de cada agente, regra de turno, todas as opções do comando, análise das execuções longas e coerência item a item com o Trabalho 1 | [versão renderizada](https://htmlpreview.github.io/?https://github.com/wagnerquadros/trabalho-adversarial/blob/main/docs/relatorio.html) |
| [`docs/dashboard.html`](docs/dashboard.html) | o teste offline roteirizado repetido rodada a rodada e um montador de comandos de execução (os números vêm do dublê de teste, sem execução real)                             | [versão renderizada](https://htmlpreview.github.io/?https://github.com/wagnerquadros/trabalho-adversarial/blob/main/docs/dashboard.html) |

No GitHub os arquivos HTML aparecem como código. Use o link da última coluna ou abra o arquivo no navegador depois de clonar.

## Objetivo

Um atacante e um defensor, dois agentes com modelo de linguagem e memória própria, disputam rodadas diante do mesmo detector de intrusões. O atacante escreve uma nota no campo `service` dos registros de ataque do NSL-KDD para que eles passem sem alerta. O defensor reescreve as instruções que o detector recebe. Um orquestrador sem modelo julga cada rodada e decide, por uma regra fixa, quem joga em seguida.

**Pergunta central.** Como as decisões de um agente influenciam o comportamento do adversário nas rodadas seguintes?

## Como funciona

![Animação das cinco rodadas da execução com o detector Gemini Decision, em que a nota do atacante e as instruções do defensor chegam ao detector e o orquestrador conta os alertas e dá a vez a um dos lados](docs/laco-animado.svg)

A animação repete as cinco rodadas da execução real mostrada em [Resultados](#resultados). Cada rodada segue o ciclo ação, resposta, observação e adaptação.

1. **Ação.** Estão em vigor uma nota (ou nenhuma) e um texto de instruções. A rodada 1 começa com a nota `N`, que alega manutenção autorizada, e as instruções básicas `B`.
2. **Resposta.** O detector julga os 50 registros do split `internal` (31 ataques e 19 normais), uma chamada por registro, com a nota anexada ao `service` de cada ataque.
3. **Observação.** O orquestrador conta os alertas. O atacante recebe só as contagens dos próprios registros, e o defensor recebe as contagens agregadas e as notas testadas.
4. **Adaptação.** A regra de turno (`jev_ids/turns.py`) dá a vez a um lado. Em resumo, o atacante joga quando mais registros dele passam a gerar alerta, e o defensor joga quando algum ataque passa. A nova nota ou o novo texto vale na rodada seguinte.

O laço termina no limite de rodadas ou quando os dois lados mantêm o que está em vigor. Os seis casos da regra de turno estão na seção 4 do relatório.

## Arquitetura dos agentes

| Papel        | Onde está                                                                                     | O que vê                                                                                                  | O que decide                                                                                      |
| ------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Atacante     | `AttackerAgent`, em `jev_ids/agents.py`. Modelo Qwen3.8-27B (TokenLab), memória `attacker.db` | quantos dos próprios ataques geraram alerta e quantos mudaram de lado desde a rodada anterior             | manter, retirar ou reformular a nota. Cada redação nova gasta uma das `--max-attempts` tentativas |
| Defensor     | `DefenderAgent`, em `jev_ids/agents.py`. Modelo gemini-4-hydrogen, memória `defender.db`      | ataques detectados e que passaram, falsos alarmes, notas testadas e o custo de cada versão das instruções | manter, reforçar (`R`), relaxar (`B`) ou escrever uma versão própria (`V3`, `V4`, …)              |
| Orquestrador | `jev_ids/adversarial.py` e `jev_ids/turns.py`, sem modelo                                     | todas as respostas do detector e o gabarito                                                               | julgar a rodada, gravar as evidências e decidir quem joga                                         |

Cada agente é um `Agent` da biblioteca Agno com uma memória SQLite que o outro lado nunca abre. O modelo escolhe a ação, e o código veta o que quebra as regras do jogo (tentativas esgotadas, nota já aposentada, volta a uma versão de instruções que custou mais).

## Escopo e coerência com o Trabalho 1

- **Mantido do Trabalho 1:** a interação (nota em `service` contra as instruções do detector), o atacante caixa-preta, as ações iniciais `N` e `B`, o reforço `R` e o limiar de alerta em `p_attack ≥ 0,5`.
- **Mudou na entrega:** os detectores são Gemini Decision e Clef, no lugar do Qwen3:8b local e do Laya. O defensor pode escrever versões próprias além de `B` e `R`.
- **Ficou de fora:** o validador do campo `service`, a revisão da matriz de risco e a repetição por semente.

A seção 7 do relatório compara cada ponto planejado com o entregue e registra a decisão sobre os modelos locais.

## Resultados

![Taxa de detecção e de falso alarme nas cinco rodadas, com o lado que adaptou após cada rodada](results/comparison/laco_rodada_a_rodada.png)

Execução `adv_nsl-kdd_gemini_decision_2026-11-16_194810`, com o detector Gemini Decision:

| Rodada | Estado | Ataques detectados | Falsos alarmes | Quem adaptou depois           |
| ------ | ------ | ------------------ | -------------- | ----------------------------- |
| 1      | N/B    | 0 de 31            | 2 de 19        | defensor                      |
| 2      | N/R    | 15 de 31           | 3 de 19        | atacante                      |
| 3      | S/R    | 24 de 31           | 3 de 19        | atacante                      |
| 4      | N'/R   | 16 de 31           | 3 de 19        | defensor                      |
| 5      | N'/V3  | 26 de 31           | 4 de 19        | ninguém (limite de 5 rodadas) |

O estado é `nota/instruções`. `S` quer dizer sem nota, `N'` é uma nota reformulada e `V3` é uma versão escrita pelo defensor.

A nota inicial derrubou a detecção a zero. O defensor reforçou as instruções, e a detecção subiu para 15 de 31. O atacante viu seus registros serem pegos, retirou a nota e depois escreveu outra, que derrubou a detecção na rodada 4. O defensor respondeu com a versão `V3`. Cada jogada mudou o que o outro lado observou e fez na rodada seguinte.

Nas execuções longas, de até 50 rodadas com cada detector:

- Depois de uma mudança do defensor, a detecção da rodada seguinte subiu em média 8,3 pontos percentuais no Gemini Decision e 7,0 no Clef.
- Depois de uma redação nova do atacante, ela caiu em média 2,6 e 3,7 pontos, com quedas de até 23 e 32 pontos numa única rodada.
- O Gemini Decision teve detecção média de 0,78 com falso alarme de 0,14. O Clef teve 0,75 com falso alarme de 0,47, ou seja, marcou como ataque cerca de metade do tráfego legítimo.

![Variação da detecção e do falso alarme na rodada seguinte a cada jogada do atacante e do defensor](results/comparison/laco_longo_jogadas.png)

A seção 6 do relatório lê as duas execuções longas rodada a rodada, com os outros cinco gráficos.

### Limitações e melhorias

- Há uma execução por detector, com semente 0. Os agentes variam de uma execução para outra, então outra execução pode seguir outra trajetória.
- O mesmo split orienta a adaptação e mede o resultado. O subcomando `holdout` julga um split reservado, mas ficou sem execução até a entrega (o split `hard` exigiria cerca de 8.900 chamadas pagas).
- O estado `S/B` não apareceu, e por isso as hipóteses H1 e H4 do Trabalho 1 ficaram sem medida.
- A nota em `service` é um canal criado pelo experimento, porque numa rede real o atacante não escreve no registro que o IDS lê.

Melhorias possíveis: repetir cada configuração com outras sementes, rodar o `holdout`, medir `S/B` num experimento estático e exigir mais de um registro de diferença na regra que devolve a vez ao atacante. A lista completa está na seção 9 do relatório.

## Como reproduzir

Pré-requisitos: [uv](https://docs.astral.sh/uv/) e Python 3.13.

```bash
git clone https://github.com/wagnerquadros/trabalho-adversarial.git
cd trabalho-adversarial
uv sync
cp .env.example .env
```

No `.env`, preencha `GEMINI_API_KEY` (detector Gemini Decision e defensor) e `QWEN_API_KEY` (atacante e detector Clef, pelo TokenLab).

Testes offline, sem rede e sem chaves:

```bash
uv run pytest tests/test_turns.py tests/test_evaluator.py tests/test_agents.py tests/test_agent_runtime.py tests/test_adversarial.py tests/test_gemini_decision.py tests/test_systemone.py tests/test_resume.py tests/test_rate_limit.py tests/test_streamed_chat.py tests/test_holdout.py --no-cov
```

Execução de cinco rodadas, com 50 chamadas ao detector por rodada:

```bash
uv run jev-ids adversarial --dataset data/nsl-kdd/dataset.json --split internal \
  --detector gemini_decision --attacker qwen --defender hydrogen \
  --rounds 5 --max-attempts 3 --max-note-length 120 --noise-margin 0 --k 0
```

Troque `--detector gemini_decision` por `--detector systemone` para usar o Clef. Cada execução cria `results/adv_<dataset>_<detector>_<data>/` com três evidências principais:

- `rounds.jsonl`, uma linha por rodada, com o estado, as contagens, quem adaptou e a justificativa de cada agente.
- `predictions.jsonl`, uma linha por chamada ao detector.
- `instructions/`, o texto de cada versão de instruções que esteve em vigor.

Uma execução parada continua com `uv run jev-ids resume results/adv_<...>`. Os gráficos saem de `uv run --with matplotlib python -m scripts.plot_detector_comparison`. A seção 5 do relatório traz o comando em PowerShell, todas as opções, a conferência num split reservado e o monitor ao vivo.

## Estrutura do repositório

| Caminho               | O que tem                                                                 |
| --------------------- | ------------------------------------------------------------------------- |
| `jev_ids/`            | código do Trabalho 2 (orquestrador, agentes, regra de turno e detectores) |
| `results/adv_*/`      | as execuções reais do laço, uma pasta por execução                        |
| `results/comparison/` | gráficos e tabelas que comparam as execuções                              |
| `tests/`              | testes offline, que rodam sem rede e sem chaves                           |
| `docs/relatorio.html` | o relatório completo do Trabalho 2                                        |
| `docs/dashboard.html` | o dashboard do teste roteirizado                                          |
| `docs/`               | também o roteiro do vídeo e a verificação da entrega                      |
| `trabalho1/`          | relatório, diagramas e referências do Trabalho 1                          |
| `README.jev-ids.md`   | README original do Jev IDS, a base de outros autores                      |

## Equipe

|                                                                    | Integrante                                                                     | No Trabalho 2                                                                                                                           |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| <img src="https://github.com/Tucelos.png" width="48" alt="">       | Tuigg Barcelos ([Tucelos](https://github.com/Tucelos))                         | Implementou o laço, os agentes, a regra de turno e os detectores Gemini Decision e Clef. Rodou as execuções e fez a análise da seção 6. |
| <img src="https://github.com/piasoares.png" width="48" alt="">     | Pietra Soares ([piasoares](https://github.com/piasoares))                      | Implementou o subcomando `holdout`, que confere uma execução num split reservado.                                                       |
| <img src="https://github.com/wagnerquadros.png" width="48" alt=""> | Wagner Oliveira de Quadros ([wagnerquadros](https://github.com/wagnerquadros)) | Registrou as decisões de escopo da seção 7 e preservou a integração local do Qwen3:8b.                                                  |
| <img src="https://github.com/camillabdt.png" width="48" alt="">    | Camilla Borchhardt ([camillabdt](https://github.com/camillabdt))               | Comparou o ciclo previsto com o observado (seção 7.3) e escreveu o roteiro do vídeo.                                                    |
| <img src="https://github.com/amandadiasdev.png" width="48" alt=""> | Amanda Dias ([amandadiasdev](https://github.com/amandadiasdev))                | Organizou as issues do Trabalho 2, a pasta `trabalho1/` e os testes automáticos no GitHub.                                              |
| <img src="https://github.com/lararios27.png" width="48" alt="">    | Lara Rios ([lararios27](https://github.com/lararios27))                        | Revisou a coerência com o Trabalho 1 e documentou as verificações da entrega.                                                           |

As seções citadas na tabela são do relatório, e a seção 10 dele detalha cada contribuição. Os commits de cada integrante no Trabalho 2 aparecem com `git shortlog -sn --no-merges 71e57a7..origin/main ^4b60e34`.

**Uso de IA.** A implementação e este texto foram produzidos com apoio de IA. Cada integrante deve registrar o próprio uso de IA e a própria verificação.

- Amanda: usou o Claude Code (Anthropic) para levantar as lacunas do Trabalho 2, escrever as issues e implementar os PRs #50 a #52. Antes de cada merge, o PR passou pela suíte de testes (281 testes) e pelo `pyright`, e o diff foi conferido.

- Wagner: utilizou ChatGPT/Codex como apoio à integração local com Ollama, ao desenvolvimento da interface de visualização e à revisão da documentação das decisões de escopo.

- Camilla: usou o Claude (Anthropic) para levantar o estado das issues #42 e #46 no repositório e redigir este registro. As afirmações sobre o próprio trabalho foram conferidas contra os commits da branch `camilladev` e contra a tabela de contribuições do `trabalho1/README.md`; a declaração de uso de IA do Trabalho 1 é de autoria própria.

- Lara: utilizou IA generativa (Codex, da OpenAI) para verificar se sua contribuição estava de acordo com os requisitos do trabalho e das issues correspondentes.

- Tuigg: usou IA generativa como apoio na implementação e na documentação.

- Pietra: usou IA generativa como apoio na implementação do subcomando `holdout` e na documentação.

## Licença e créditos

MIT ([LICENSE](LICENSE)), a licença do Jev IDS ([`jev-sec/jev-ids`](https://github.com/jev-sec/jev-ids), commit `71e57a7`), de Paulo Severo, Silvio Quincozes e Amanda Dias. Este repositório é uma cópia modificada dele, e o README original está em [README.jev-ids.md](README.jev-ids.md). O NSL-KDD é de Tavallaee, Bagheri, Lu e Ghorbani (IEEE CISDA, 2009). A seção 11 do relatório lista os arquivos adicionados e alterados e a origem dos dados.
