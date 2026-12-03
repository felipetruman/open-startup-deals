# Open Startup Deals · verificação e recuperação do catálogo público

**Status** · Proposta inicial para revisão, 2026-12-03.

## Contexto e escolha

O [README](../../../README.md) define o Site privado como fonte da verdade, o radar como publicador e a verificação independente em [GitHub Actions](../../../.github/workflows/catalog-health.yml). O [exportador](../../../scripts/catalog_public.py) já aplica allowlist, verifica URLs e privacidade e controla retenção de IDs e redução de volume. O primeiro marco documenta como diagnosticar uma rodada bloqueada, validar uma recuperação e manter evidência pública útil para o público brasileiro.

| Abordagem | Consequência |
| --- | --- |
| Reusar exportador, dataset e auditoria existentes | Permite testar uma recuperação sem depender de integração adicional. |
| Criar um segundo publicador | Duplica a decisão de publicação e pode divergir do radar existente. |

Adotar a primeira abordagem. Distinguir idade do snapshot e idade da evidência de cada oferta. Uma oferta entra com link oficial, elegibilidade, prazo e data de verificação quando conhecidos. Tratar valor anunciado como oferta do fornecedor. Candidaturas, saldos, notas, contatos privados e dados de pagamento permanecem restritos à fonte privada.

## Critérios de aceitação

1. Uma captura sintética válida exporta e passa no verificador de schema, contagem e privacidade em diretório descartável.
2. Dados duplicados, suspeitos de PII, links inválidos, redução inesperada ou retenção abaixo do limiar impedem promoção. O snapshot anterior permanece como referência até uma recuperação validada.
3. O roteiro distingue indisponibilidade da fonte, falha de exportação e snapshot obsoleto. A ausência de coleta bem-sucedida mantém o timestamp anterior.
4. Uma saída agregada registra horário da coleta, contagem, motivo e revisão. Em caso de recuperação real, o operador valida o resultado antes de promover a captura.
