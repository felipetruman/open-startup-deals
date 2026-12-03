# Recuperação do catálogo público

O radar lê o Site e publica às 09:00 e 21:00. O GitHub Actions verifica integridade e idade às 09:50 e 21:50, no horário de Brasília. O limite de idade do catálogo é de 13 horas a partir de `snapshot_at`. A data `verified` pertence a cada oferta e orienta a revisão da evidência e da elegibilidade.

## 1. Identificar o ponto da falha

| Sinal | Ação |
| --- | --- |
| Site indisponível, sem acesso ou captura incompleta | Registrar o bloqueio no radar. Preservar o snapshot anterior e seu timestamp. |
| Exportação recusa dados duplicados, inválidos ou privados | Corrigir a origem ou repetir a captura após o erro. Usar apenas diagnóstico redigido no registro. |
| Retenção abaixo de 80% dos IDs anteriores | Tratar como captura possivelmente parcial, mesmo se a contagem total for igual ou maior. Conferir o lote completo na origem. |
| Contagem menor e retenção de pelo menos 80% | Revisar os IDs ausentes e registrar o motivo para cada remoção legítima. Só aplicar `--allow-shrink` após essa revisão. |
| Snapshot íntegro, mas acima de 13 horas | Conferir a última coleta e publicação do radar. Recuperar com uma captura nova e válida. |

## 2. Preparar um candidato

No checkout do repositório, criar uma área privada fora da árvore de trabalho. Usar uma revisão pública anterior validada como referência. Se `HEAD` contiver o snapshot defeituoso, substituir `HEAD` pelo SHA íntegro escolhido.

```bash
WORK="$(mktemp -d)"
git show HEAD:data/deals.json > "$WORK/previous.json"
python scripts/catalog_public.py check --input "$WORK/previous.json"
```

Após uma leitura autorizada e completa de `GET /api/catalog-sync`, guardar a resposta em `"$WORK/private.json"`. Definir `COLLECTED_AT` com o horário real da coleta bem-sucedida, em ISO 8601 com fuso explícito. Se qualquer checagem falhar, interromper a sequência. O arquivo bruto fica fora do Git e do registro do incidente.

```bash
python scripts/catalog_public.py export \
  --input "$WORK/private.json" \
  --previous "$WORK/previous.json" \
  --output "$WORK/candidate.json" \
  --collected-at "${COLLECTED_AT:?defina o horário real da coleta}"
python scripts/catalog_public.py check --input "$WORK/candidate.json" --max-age-hours 13
```

## 3. Revisar e registrar

1. Comparar o conjunto de IDs e as contagens. Para cada remoção legítima, registrar a evidência de encerramento ou remoção na origem. Se a retenção estiver abaixo de 80%, manter o incidente em aberto.
2. Revisar uma amostra de ofertas alteradas para o público brasileiro. Conferir link oficial, elegibilidade, prazo e última verificação. Registrar campos desconhecidos como lacunas.
3. Registrar responsável, horário UTC da coleta, SHA público anterior, contagens, causa, resultado dos comandos e decisão. A promoção usa o fluxo autorizado do radar, após revisão do candidato.
4. Se a revisão ou promoção falhar, manter o snapshot válido anterior. Se for necessário restaurá-lo, recuperar os bytes da revisão validada com seu timestamp original. Remover a captura privada temporária conforme o procedimento da operação.

## Evidência do ensaio

O ensaio de implementação usa dados sintéticos para a indisponibilidade e a recuperação. Para o catálogo que já está no GitHub, a checagem de integridade pode ser executada por leitura. A idade reportada pelo verificador segue o timestamp publicado e muda com o tempo.
