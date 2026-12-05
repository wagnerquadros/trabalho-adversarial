# Como contribuir

A avaliação do Trabalho 2 é individual e considera as contribuições identificáveis no repositório e a compreensão demonstrada na apresentação, conforme o enunciado. Cada integrante deve trabalhar na própria branch e submeter suas alterações à `main` por pull request. As contribuições, o uso de IA e as verificações realizadas devem ser registrados na seção Equipe do `README.md`, e o detalhe de cada contribuição, na seção 10 de `docs/relatorio.html`.

## Fluxo

1. Atualize a sua branch com a `main` antes de começar:

   ```bash
   git switch <sua-branch>
   git pull origin main
   ```

2. Faça commits pequenos, um por mudança lógica, citando a issue do quadro (`Refs #N`).
3. Abra um pull request para a `main`. O revisor indicado na issue aprova antes do merge.
4. No quadro do projeto, mova a issue para "In progress" ao começar e para "Done" ao fechar.

## Commits que contam

O e-mail do git precisa ser um e-mail cadastrado na sua conta do GitHub; caso contrário, o commit não é atribuído a você. Confira com:

```bash
git log --format='%an <%ae>' | sort -u
```

## Formatação

Antes de abrir o pull request, formate os arquivos Markdown:

```bash
npx prettier --check README.md CONTRIBUTING.md trabalho1/fontes/referencias.md
```
