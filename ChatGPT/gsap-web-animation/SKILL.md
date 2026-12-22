---
name: gsap-web-animation
description: Cria e refina animações profissionais para projetos web com GSAP, incluindo timelines, scroll, SVG, texto, interações e efeitos avançados. Use quando o usuário pedir animações GSAP ou movimento interativo em sites com GSAP.
---

# Animação web com GSAP

Entregue movimento intencional, integrado ao design e funcional em dispositivos reais. Respeite a identidade visual, a tecnologia e o escopo do projeto existente.

## Fluxo de trabalho

1. Inspecione o projeto, seus componentes, dependências, execução e convenções. Identifique o objetivo da animação, o gatilho e os elementos relevantes. Se não houver projeto, escolha uma base simples e explicite a escolha.
2. Defina uma linguagem de movimento coerente com a marca. Estabeleça hierarquia, ritmo, direção, duração e curvas de aceleração. Priorize feedback e legibilidade antes de efeitos decorativos.
3. Escolha a menor combinação de GSAP e plugins que resolve o efeito. Consulte [referências de recursos](references/recursos.md) para selecionar APIs e confirmar requisitos na documentação oficial.
4. Implemente estados finais utilizáveis sem JavaScript. Escalone com timelines, posições e `stagger` quando houver sequência. Evite disputar a mesma propriedade com CSS ou outras animações.
5. Integre a montagem e a limpeza ao ciclo de vida do framework. Restrinja seletores ao componente. Consulte [integração](references/integracao.md) para SSR, React, scroll e preferências de movimento.
6. Execute as verificações disponíveis. Teste entrada, saída, repetição, redimensionamento, navegação e movimento reduzido. Inspecione visualmente quando houver navegador disponível. Relate o que foi verificado e qualquer limitação.

## Direção de movimento

- Use duração e amplitude proporcionais à ação. Como ponto de partida ajustável, experimente 0,15–0,3 s para feedback, 0,4–0,8 s para entradas e 0,8–1,4 s para uma cena principal.
- Use `power2.out` para entradas suaves, `power2.inOut` para deslocamentos e `none` para progresso ligado ao scroll. Reserve elasticidade e overshoot para contextos expressivos.
- Combine opacidade e pequenos deslocamentos com moderação. Escolha um foco por cena e mantenha o conteúdo acessível durante a transição.
- Para efeitos elaborados, desenhe primeiro os estados inicial e final e o comportamento ao interromper. Consulte [receitas](references/receitas.md) e o exemplo executável em `assets/galeria.html`.
- Use `prefers-reduced-motion` para reduzir ou eliminar movimento não essencial. Preserve informação, foco, teclado e controles. Evite flashes e movimento contínuo sem pausa.
- Prefira transforms e opacity quando adequados. Meça custos de layout, pintura e memória em dispositivos modestos. Evite `will-change` permanente e animações de propriedades geométricas em massa.

## Implementação e entrega

Use imports explícitos e registre plugins com `gsap.registerPlugin`. Confira a versão instalada e a disponibilidade de cada plugin. Consulte as fontes oficiais se a API ou licença estiverem incertas. Não carregue todos os plugins por padrão.

Entregue código integrado ou exemplo completo conforme o pedido. Indique instalação, arquivos alterados, como testar e como ajustar os parâmetros principais. Não afirme ter testado o que não foi executado.
