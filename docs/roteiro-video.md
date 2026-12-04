# Roteiro do vídeo do Trabalho 2

Roteiro da apresentação gravada, com uma parte por integrante ligada ao que a pessoa fez no repositório (issue #40). A avaliação é individual e considera a compreensão demonstrada por cada um, então cada parte é falada por quem construiu aquilo.

Duração prevista: 10 a 12 minutos, 12 slides. Os slides acompanham este roteiro; os números citados aqui saem todos das seções 6 e 7 do [README](../README.md).

## Pendências antes de gravar

- [ ] Linha de uso de IA de Tuigg no [`trabalho1/README.md`](../trabalho1/README.md) (issue #46).
- [ ] Linhas de contribuição de Tuigg, Pietra e Lara na seção 10 do README (issue #42).
- [ ] Parte de Lara definida (ver abaixo).
- [ ] Decidir se o `holdout` será executado até a gravação; a fala de Pietra muda conforme a resposta.
- [ ] Publicar o vídeo e o PDF dos slides e pôr os dois links no início do README.

## A divisão

| # | Slide | Quem | Tempo | Por que essa pessoa |
|---|---|---|---|---|
| 1 | Abertura | Amanda | 45s | Organizou o repositório e as issues do Trabalho 2 |
| 2 | A pergunta e o recorte | Lara | 1min | A definir — ver observação abaixo |
| 3 | Os três modelos | Wagner | 1min15 | Integrou o Qwen3:8b local e a interface de visualização |
| 4 | A rodada e a regra de turno | Camilla | 1min | Escreveu a seção 7.3, que usa a notação de estados |
| 5 | Demonstração, cinco rodadas | Tuigg | 1min30 | Rodou as execuções e corrigiu o prompt do atacante |
| 6 | O que abrir na gravação | Amanda | 1min | Montou o workflow de testes e a organização dos resultados |
| 7 | O laço longo | Tuigg | 1min30 | Rodou as duas execuções longas e fez os gráficos |
| 8 | O efeito de cada jogada | Tuigg | 1min15 | Mesma origem: os dados das execuções longas |
| 9 | Os dois detectores | Wagner | 1min | Trabalhou com avaliação comparativa de detectores |
| 10 | Coerência com o Trabalho 1 | Camilla | 1min30 | Seção 3.4 no T1 e seção 7.3 no T2 |
| 11 | Limitações | Pietra | 1min15 | Implementou o subcomando `holdout` |
| 12 | Fechamento | Amanda | 1min | Fecha retomando a pergunta central |

**Sobre a parte de Lara.** Ela ainda não tem commit do Trabalho 2 na `main`, e a avaliação é por contribuição identificável no repositório. Uma tarefa que cabe num PR pequeno e cobre uma lacuna real: registrar na seção 9 que as hipóteses H1 e H4 são inalcançáveis pelo desenho atual do laço — o estado `S/B` não ocorre em nenhuma das oito execuções (seção 7.3), então medi-las exigiria uma execução estática com notas fixas e instruções `B` e `R`, que é a etapa 4 da seção 4.5 do Trabalho 1.

## A demonstração gravada

Entre os slides 5 e 6, gravar uma execução real com pelo menos três rodadas:

```bash
uv run jev-ids adversarial --dataset data/nsl-kdd/dataset.json --split internal \
  --detector gemini_decision --attacker qwen --defender hydrogen \
  --rounds 5 --max-attempts 5 --max-note-length 120 --k 0
```

Mostrar em cada rodada, na saída do comando: a nota do atacante, o rótulo das instruções em vigor e a taxa de detecção.

Depois abrir, de uma execução já versionada, os três arquivos de evidência:

- `results/adv_<...>/rounds.jsonl` — uma linha por rodada, com estado, nota, versão das instruções, vereditos, quem adaptou e por quê;
- `results/adv_<...>/instructions/` — o texto de cada versão, com o sha256 que as rodadas referenciam;
- `results/adv_<...>/predictions.jsonl` — um veredito por registro, de onde saem todas as taxas.

Vale dizer na gravação que nenhum número do deck foi digitado à mão: todos saem desses arquivos.

## Os pontos que não podem faltar

**A resposta à pergunta central** (slide 8). Depois de uma mudança do defensor, a detecção da rodada seguinte sobe em média 8,3 pontos percentuais no Gemini Decision e 7,0 no Clef. Depois de uma redação nova do atacante, cai 2,6 e 3,7 pontos, descontadas as retiradas da nota. A influência é assimétrica, mas de picos: a melhor redação nova tirou 23 pontos numa única rodada no Gemini Decision e 32 no Clef. O falso alarme só se move depois de jogadas do defensor.

**A coerência com o Trabalho 1** (slide 10). Os três primeiros passos do ciclo previsto (`N/B → N/R → S/R`) conferem nas oito execuções, nas mesmas rodadas. O quarto diverge: o previsto era `S/B`, o observado é `N'/R`. O estado `S/B` não ocorre em nenhuma rodada de nenhuma execução, e o rótulo `B` aparece oito vezes no total, uma por execução, sempre na rodada 1. Por isso H1 e H4 ficam sem medida.

**As limitações** (slide 11), da seção 9: um split só orienta a adaptação e mede o resultado; uma execução por detector, com semente 0; parte da política está nos prompts; e, numa rede real, o atacante não escreve no campo que o IDS lê.

**O que foi trocado em relação ao Trabalho 1** (slide 3), da seção 7.1: Qwen3:8b e Laya saíram do laço adaptativo por integração e disponibilidade, não por inferioridade medida.

## Honestidade da apresentação

Três coisas que o relatório registra e que valem ser ditas em voz alta, porque são o tipo de coisa que uma apresentação costuma esconder:

- As duas execuções longas pararam cedo em `stable` por um defeito no prompt do atacante, corrigido em `eb22cd8`; elas foram retomadas com `resume`, não refeitas por cima.
- O F1 médio do Clef (0,72) fica abaixo do de um detector que alertasse em tudo (0,77) nesta base.
- A medição no conjunto reservado (`holdout`) ficou sem execução, e a seção 9 diz isso com o custo que ela teria.
