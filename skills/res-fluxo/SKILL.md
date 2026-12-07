---
name: res-fluxo
description: Continue a RES study into implementation when the user requests the full RES workflow, asks to build from a RES study, or explicitly invokes res-fluxo. An ordinary RES study or request for its report and ZIP belongs to reverse-engineering-saas.
---

# Fluxo RES de implementação

O usuário escolhe este fluxo ao pedir para construir a partir do estudo, indicar uma etapa de implementação ou chamar `$res-fluxo`. Um pedido de pesquisa, inclusive para avaliar um futuro aplicativo, é atendido pela [skill oficial de estudo](../reverse-engineering-saas/SKILL.md) até a entrega de `REPORT.html` e do ZIP. A presença de `BUILD.md` indica que a base pode ser usada para construir. A escolha de iniciar a construção cabe ao usuário.

Quando ele escolher o fluxo, use a pasta ou o ZIP do estudo que ele indicou. Se ele pediu o fluxo completo desde o início e ainda falta o estudo, execute a skill oficial e use a base que ela entregar. Reaproveite a base já disponível ao retomar em outro chat.

Leia as [convenções de implementação](references/continuation.md). Comece pela [arquitetura](../res-architect/SKILL.md) ou pela primeira etapa pendente. Continue no escopo pedido com as skills de [design](../res-design/SKILL.md), [construção](../res-build/SKILL.md), [backend](../res-backend/SKILL.md), [testes](../res-test/SKILL.md) e [comparação](../res-diff/SKILL.md). As etapas de [pesquisa de mercado](../res-entrepreneur/SKILL.md), [marca](../res-brand/SKILL.md), [lançamento](../res-launch/SKILL.md) e [publicação](../res-deploy/SKILL.md) estão disponíveis conforme o objetivo e a autorização do usuário.
