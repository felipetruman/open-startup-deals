# Plano de implementação · Recuperação do catálogo público

> Executar tarefa por tarefa com `superpowers:executing-plans` após revisão da [spec](../specs/2026-12-03-public-catalog-recovery-design.md). As caixas registram trabalho futuro.

**Objetivo** · Diagnosticar a falha de atualização e validar uma recuperação auditável a partir do radar e do exportador existentes.

**Arquitetura e stack** · Python 3.12+, unittest, JSON e GitHub Actions. O Site privado continua como fonte de dados e o GitHub recebe somente a projeção pública.

## Restrições e pontos de revisão

- Preservar a allowlist, a retenção mínima padrão de 80% e o bloqueio de redução inesperada. O radar publica a captura real. O workflow de saúde tem acesso de leitura.
- Registrar `snapshot_at` no sucesso da coleta e `verified` por oferta. Nenhum desses campos prova elegibilidade ou concessão.
- Fixtures e logs versionados usam dados sintéticos. Conferir tratamento de dado pessoal embutido em texto aceito, inconsistência entre contagem e corpo, e redução legítima.

## Marcos para implementação

### 1. Fixar baseline e contrato

**Arquivos** · `scripts/catalog_public.py`, `tests/test_catalog_public.py`, `.github/workflows/catalog-health.yml`, `data/deals.json`.

- [ ] Registrar o SHA de `main` e executar `python -m unittest discover -s tests -v`.
- [ ] Executar `python scripts/catalog_public.py check --input data/deals.json` e registrar contagem e timestamp sem copiar registros privados.
- [ ] Ler o workflow e documentar a diferença entre a auditoria de schema e a checagem agendada de idade (`--max-age-hours 13`).
- [ ] Guardar a saída redigida e confirmar o comportamento de saída diferente de zero para snapshot obsoleto em fixture.

### 2. Cobrir perda de integridade e privacidade

**Arquivos** · `tests/test_catalog_public.py` e `scripts/catalog_public.py` quando houver regressão demonstrada.

- [ ] Adicionar casos que faltarem para duplicata, texto permitido com e-mail, URL inválida, redução e sobreposição inferior a 80%, usando `tempfile.TemporaryDirectory`.
- [ ] Executar os testes e distinguir código que já atende do defeito reproduzido. Para cada falha de exportação, verificar retorno diferente de zero e bytes anteriores idênticos no destino.
- [ ] Corrigir a menor fronteira afetada se a prova falhar. Testar que uma captura válida gera `record_count` coerente, conteúdo em ordem estável e o timestamp real da fixture.
- [ ] Rodar novamente a suíte e registrar o diff do código, quando houver, e a saída dos testes.

### 3. Implementar o roteiro de recuperação

**Arquivos** · Novo `docs/catalog-recovery.md` e link no `README.md` durante a implementação.

- [ ] Documentar uma tabela de decisão para falha de leitura, retenção rejeitada, exportação inválida, catálogo antigo e redução legítima.
- [ ] Ensaiar a exportação com `python scripts/catalog_public.py export --input "$CAPTURE" --previous "$SNAPSHOT" --output "$CANDIDATE" --collected-at "$COLLECTED_AT"`, usando caminhos temporários e a data da captura sintética.
- [ ] Executar `python scripts/catalog_public.py check --input "$CANDIDATE"`. Comparar IDs, amostra de elegibilidade BR, fontes oficiais e idade da prova. Em redução legítima, exigir análise humana e guardar a lista de IDs removidos antes de considerar `--allow-shrink`.
- [ ] Registrar responsável, timestamp UTC, contagem anterior/nova, motivo e decisão. Repetir com a fonte indisponível e comprovar que o snapshot anterior e seu timestamp foram preservados.

### 4. Fechar a verificação operacional

**Arquivos** · Novo `docs/catalog-recovery.md`, workflow e registro de incidente do radar.

- [ ] Simular incidente e recuperação com uma segunda pessoa ou em checkout limpo. Cronometrar diagnóstico e registrar saídas.
- [ ] Confirmar que o procedimento manda restaurar somente uma revisão pública anterior que já passou na validação, sem atualizar artificialmente a idade.
- [ ] Conferir que os horários do radar e auditoria reproduzem o README vigente. Uma publicação real passa pela autorização e pelo canal já adotado pelo projeto.
- [ ] Executar a suíte e a validação do catálogo público novamente. Registrar limitações do teste e atualizar links.

## Evolução após o marco

| Próxima fase | Pré-condição e entrega |
| --- | --- |
| Qualidade das ofertas | Após o ensaio, medir cobertura de fonte, elegibilidade BR e última verificação por categoria; manter candidaturas e saldos na fonte privada. |
| Histórico de mudanças | Com o contrato de IDs estável, definir diffs de oferta adicionada, atualizada e encerrada a partir dos snapshots públicos válidos. |
| Operação contínua | Medir atraso, falhas classificadas e tempo de recuperação antes de propor mudanças de cadência ou responsáveis. |

## Encerramento e reversão

Aceite exige um ensaio válido, um incidente simulado, resultados da suíte e procedimento revisado. Se uma recuperação for inválida, preservar o último snapshot válido e registrar o estado obsoleto até uma nova coleta bem-sucedida. O README é atualizado somente na implementação do roteiro.
