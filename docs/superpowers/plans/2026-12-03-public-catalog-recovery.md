# Plano inicial · recuperação do catálogo público

> Após revisão da [spec](../specs/2026-12-03-public-catalog-recovery-design.md), usar `superpowers:executing-plans`. Reaproveitar os comandos e testes do repositório.

- [ ] **Confirmar a linha de base.** Ler `scripts/catalog_public.py`, `tests/test_catalog_public.py` e o workflow de saúde. Executar `python -m unittest discover -s tests -v` e `python scripts/catalog_public.py check --input data/deals.json`.
- [ ] **Preparar matriz sintética.** Usar catálogo completo, duplicata, URL inválida, PII e queda inesperada. Rodar `export` com arquivos temporários e um snapshot anterior de teste. Comparar códigos de saída e conteúdo sem escrever em `data/`.
- [ ] **Redigir protocolo de recuperação.** Conferir a última leitura válida no radar e a idade no workflow de saúde. Validar a captura recuperada antes de qualquer promoção. Manter a revisão humana para uma redução legítima.
- [ ] **Registrar qualidade das ofertas.** Definir uma amostra pequena para conferir link oficial, elegibilidade no Brasil, prazo, data da prova e valor anunciado. Registrar lacunas de forma explícita.
- [ ] **Registrar resultado da rodada.** Anotar horário da coleta e revisão, contagem, categoria de bloqueio ou evidência de recuperação. Utilizar somente dados públicos ou sintéticos no dossiê.

A fase documental não dispara o radar, não grava no dataset e não acessa o catálogo privado.
