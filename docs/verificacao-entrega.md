# Verificação da entrega do Trabalho 2

Conferência de Lara Rios em 02/12/2026, referente às issues #42, #43, #46 e #47. A base examinada foi a `main` no commit `c4820342704805cd647eb0e964ab0bb8d97ecb85`; as correções de documentação foram preparadas na branch `lara` para revisão por pull request.

**Situação: revisão parcial.** Este registro identifica as verificações executadas e as pendências. A conclusão da #47 depende da versão final entregue, do enunciado completo, dos links de apresentação e das contribuições que ainda faltam.

## 1. Instalação e testes em uma cópia limpa

Foi criado um clone novo de `https://github.com/wagnerquadros/trabalho-adversarial.git`, na branch `main`, e conferido seu commit de origem. A cópia foi instalada isoladamente da pasta de trabalho; nenhum arquivo `.env` ou banco de memória da máquina foi copiado.

| Verificação                      | Resultado                                                                                                                                                                              |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Commit do clone                  | `c4820342704805cd647eb0e964ab0bb8d97ecb85`                                                                                                                                             |
| CI da base em Linux              | **Aprovada:** 281 testes, 99,03% de cobertura e 37,64 s; Python 3.13.18. [Execução no GitHub Actions](https://github.com/wagnerquadros/trabalho-adversarial/actions/runs/46900373557). |
| Ambiente                         | Windows, Python 3.13.12 e uv 0.12.23.                                                                                                                                                  |
| `uv sync --locked --no-progress` | Aprovado: ambiente instalado a partir de `uv.lock`.                                                                                                                                    |
| `uv run pytest`                  | 278 aprovados e **3 falhas de compatibilidade no Windows**, em 120,08 s; código de saída 1 e cobertura de 99,03%, acima do mínimo de 80%.                                              |
| Arquivos rastreados do clone     | Sem alterações após instalação e testes, conforme `git status --porcelain`.                                                                                                            |

As três falhas ocorreram no clone da base, antes de qualquer edição de código:

- `tests/test_chatgpt.py::test_expired_token_is_refreshed_and_saved`: o teste esperava permissões `0o600`, mas o Windows reportou `0o666`.
- `tests/test_run.py::test_each_committed_prompt_pair_matches_its_card[nsl-kdd]` e `[cicids2017]`: o texto dos prompts no checkout contém quebras de linha `CRLF`, enquanto a asserção procura a linha de colunas delimitada por `LF`.

A verificação isolada das duas asserções de colunas confirmou que elas falham com o texto original e são satisfeitas ao trocar apenas `CRLF` por `LF`, em memória, sem alterar os arquivos. Para a outra falha, a [documentação do Python](https://docs.python.org/3.13/library/os.html#os.chmod) informa que `chmod` no Windows controla apenas o atributo de somente leitura; os demais bits de permissão são ignorados. A asserção de `0o600` pressupõe a semântica de permissões de sistemas Unix.

A CI do mesmo commit foi conferida diretamente nos logs do GitHub Actions: em Linux, com Python 3.13.18, os 281 testes passaram, com 99,03% de cobertura. Esse é o resultado da validação automatizada da base. A execução local em Windows ficou registrada separadamente, com 278 aprovados e três incompatibilidades de plataforma e checkout; elas não apontam, por si, defeito na lógica dos agentes. Nenhum teste foi removido, ignorado ou alterado nesta revisão. A execução Linux foi a da CI, não uma execução local nesta máquina.

A primeira instalação em uma pasta temporária foi impedida por um `pyproject.toml` inválido existente no diretório pai, fora do repositório. O clone foi transferido para uma pasta isolada, sem alterar esse arquivo externo ou os arquivos rastreados do projeto, e a instalação foi repetida com sucesso.

As verificações usam a suíte offline existente. Não foram iniciadas novas execuções pagas de `adversarial` ou `holdout`; os resultados experimentais citados abaixo são os já versionados pelo grupo.

## 2. Conferência das evidências da #43

A leitura de `rounds.jsonl` nas oito pastas `results/adv_*` confirmou:

| Execução, identificada pelo sufixo   | Rodadas | Estados iniciais                 |
| ------------------------------------ | ------: | -------------------------------- |
| Gemini Decision, `2026-11-16_191637` |       2 | `N/B → N/R`                      |
| Gemini Decision, `2026-11-16_193907` |       2 | `N/B → N/R`                      |
| Gemini Decision, `2026-11-16_194810` |       5 | `N/B → N/R → S/R → N'/R → N'/V3` |
| Gemini Decision, `2026-11-17_130454` |       5 | `N/B → N/R → S/R → N'/R → N'/V3` |
| Gemini Decision, `2026-11-17_133213` |       5 | `N/B → N/R → S/R → N'/R → N'/V3` |
| Gemini Decision, `2026-11-17_142949` |      50 | `N/B → N/R → S/R → N'/R → N'/V3` |
| Clef, `2026-11-16_201829`            |       5 | `N/B → N/R → S/R → N'/R → N'/V3` |
| Clef, `2026-11-17_175116`            |      47 | `N/B → N/R → S/R → N'/R → N'/V3` |

Foram confrontadas as contagens de todas as **121 rodadas** com as **6.050 previsões** correspondentes, agrupadas por execução e rodada. Foram contados ataques detectados, ataques sem alerta, falsos alarmes, falhas e os totais de ataques e registros legítimos; nenhuma divergência foi encontrada em relação a `rounds.jsonl`. Também foi conferido o SHA-256 dos arquivos de instruções referenciados por cada rodada, sem divergência.

Todas as oito execuções usam a semente 0. `B` aparece uma vez por execução, sempre na primeira rodada. `S/B` não aparece. Portanto, a sequência de três estados iniciais está presente nas seis execuções que alcançaram a terceira rodada; as duas restantes terminaram antes dela.

As previsões das três primeiras rodadas das duas execuções longas também foram contadas independentemente de seus resumos. Em cada rodada foram julgados 31 ataques e 19 registros legítimos, sem falha de chamada nesses recortes:

| Detector        | Rodada | Ataques detectados | Falsos alarmes |
| --------------- | -----: | -----------------: | -------------: |
| Gemini Decision |      1 |               0/31 |           2/19 |
| Gemini Decision |      2 |              15/31 |           3/19 |
| Gemini Decision |      3 |              24/31 |           3/19 |
| Clef            |      1 |               1/31 |          11/19 |
| Clef            |      2 |              16/31 |          10/19 |
| Clef            |      3 |              31/31 |          10/19 |

O código do defensor permite `relax` para retornar a `B`, sujeito aos vetos de custo (`_text_in_force_after` e `_refusal`, em [agents.py](../jev_ids/agents.py)). O teste existente de retorno a uma versão com custo menor está em [test_agents.py](../tests/test_agents.py). A ausência de `S/B` nas trajetórias registradas não demonstra impossibilidade desse estado.

As correções da seção 7 e o acréscimo da seção 9 do [relatório](relatorio.html) delimitam essas conclusões às execuções existentes. Para H1 falta a comparação `N/B` × `S/B`; para H4, `S/B` × `S/R`. O experimento estático previsto no Trabalho 1 permanece como trabalho não realizado.

## 3. Organização e verificações documentais

| Verificação                                                     | Resultado                                                                                                                                                                                                                             |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Links relativos nos relatórios e nas referências                | 41 referências locais verificadas nos dois READMEs, nas referências do T1, no CONTRIBUTING e neste registro, incluindo imagens; nenhum destino ausente. URLs externas e permissões de acesso não foram validadas por essa busca.      |
| Busca textual por padrões de credenciais em arquivos rastreados | `git grep -I -l -E` não encontrou candidatos para os padrões consultados: chaves Google com prefixo `AIza`, tokens `sk-ant-`, `sk-proj-`, `ghp_` e `github_pat_`. Código de saída 1, sem erro. A conclusão se limita a esses padrões. |
| Referência ao diagrama de superfície de ataque do T1            | A referência atual aponta para o PNG existente; não foi substituída por um fonte ausente.                                                                                                                                             |
| Caminhos do dashboard e orientações de contribuição             | Já corrigidos por Wagner: execução e `.env` na raiz do repositório e referência à avaliação do T2.                                                                                                                                    |
| Benchmarks do T1                                                | Os links para `trabalho1/jev-ids/results/paper/` foram preservados; não foram trocados pelos resultados diferentes da raiz.                                                                                                           |
| Registro de Lara na seção 10                                    | Preenchido nesta branch com a revisão de H1/H4, a conferência das trajetórias e este registro. A entrada na `main` depende do pull request e do merge.                                                                                |

## 4. Rastreabilidade dos critérios de avaliação

Os critérios abaixo foram transcritos da imagem da seção 4 do enunciado fornecida por Lara. A seção 2 completa ainda não foi disponibilizada nesta conferência; sua checagem item a item permanece pendente.

| Critério                                               | Pontos | Evidência no repositório                                                            | Situação da conferência                                                                                                  |
| ------------------------------------------------------ | -----: | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Delimitação do escopo e coerência com a proposta       |     15 | Seções 1 e 7 do [relatório](relatorio.html); relatório do Trabalho 1                | Comparação revisada, incluindo modelos trocados, componentes não implementados e comparações sem medida.                 |
| Implementação e funcionamento dos agentes              |     30 | Seções 2, 3 e 8; `jev_ids/agents.py`, `agent_runtime.py`, `adversarial.py` e testes | Código e contratos inspecionados; resultado da suíte registrado na seção 1.                                              |
| Demonstração das rodadas adversariais e adaptação      |     35 | Seções 4 e 6; `rounds.jsonl`, `instructions/` e `predictions.jsonl`                 | Evidências versionadas conferidas; vídeo e links finais ainda pendentes.                                                 |
| Qualidade da demonstração e análise dos resultados     |     15 | Seções 6, 7 e 9; resultados das duas execuções longas                               | Recortes iniciais recalculados; limites de H1/H4 explicitados. Conferência do vídeo pendente.                            |
| Organização do repositório e contribuições individuais |      5 | Seção 10, CONTRIBUTING e histórico filtrado do T2                                   | A contribuição local de Lara foi registrada; faltam registros individuais, integração na `main` e fechamento da entrega. |

Esta tabela registra evidências e pendências; não estima a nota individual de nenhum integrante.

## 5. Pendências para concluir a entrega

- [ ] Conferir todos os requisitos da seção 2 do enunciado completo.
- [ ] Tuigg preencher o próprio uso de IA e a própria verificação no relatório do Trabalho 1 (#46).
- [ ] Tuigg e Pietra preencherem suas contribuições e seu uso de IA no README do Trabalho 2; cada declaração é de responsabilidade do próprio integrante.
- [ ] Publicar e conferir o vídeo e o PDF dos slides do Trabalho 2, incluindo os links no início do README (#40).
- [ ] Atualizar a parte de Lara no roteiro do PR #59 e corrigir a afirmação de que três estados aparecem nas oito execuções; apenas seis alcançaram a terceira rodada. O roteiro está em outra branch e não foi alterado nesta revisão.
- [ ] Abrir o PR da contribuição de Lara, revisar e integrar à `main` (#42).
- [ ] Revalidar as verificações afetadas por alterações posteriores no commit escolhido para a entrega.
- [ ] Criar e publicar a tag `t2-entrega` no commit final, depois das verificações (#47).
- [ ] Encerrar somente as issues cujos critérios de pronto foram atendidos e concluir o milestone (#47).

A tarefa de documentar a limitação de H1/H4 não exige executar agora as comparações pagas. As pendências de apresentação, das declarações individuais e do enunciado completo não foram marcadas como concluídas.
