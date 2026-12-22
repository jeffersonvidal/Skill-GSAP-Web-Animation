# Skill `gsap-animations`: guia de uso

Skill para o Claude criar animações web profissionais com **GSAP (GreenSock)**: timelines, scroll storytelling, texto, SVG, transições de layout e microinterações.

## O que você recebe

```
gsap-animations/
├── SKILL.md                      # instruções principais (o Claude lê sempre que a skill dispara)
├── references/
│   ├── core.md                   # tweens, timelines, easing, stagger, utils, quickTo, matchMedia
│   ├── scrolltrigger.md          # scroll, pin, scrub, horizontal, snap, batch, ScrollSmoother, Lenis
│   ├── plugins.md                # SplitText, Flip, DrawSVG, MorphSVG, MotionPath, Draggable, Observer...
│   ├── frameworks.md             # React (useGSAP), Next.js, Vue, Svelte, Angular, Astro
│   ├── recipes.md                # 14 receitas prontas (hero, marquee, magnético, cursor, transição de página...)
│   └── quality-checklist.md      # acessibilidade, performance, robustez, tabela de debug
└── assets/examples/
    ├── 01-hero-text-reveal.html      # SplitText + timeline + botão magnético + marquee
    ├── 02-scroll-storytelling.html   # ScrollTrigger pin/scrub + DrawSVG + MotionPath + scroll horizontal
    └── 03-flip-gallery.html          # Flip: filtro, grade/lista e cartão expansível
```

O Claude carrega as referências **só quando precisa** (divulgação progressiva), então o SKILL.md fica enxuto.

## Como instalar

1. Baixe o arquivo `gsap-animations.skill`.
2. No Claude, abra **Configurações → Capacidades/Skills** e envie o arquivo (ou use o botão de salvar no cartão do arquivo, se sua conta permitir).
3. Ative a skill. Em contas de equipe, o administrador pode precisar liberar skills.

## Quando ela dispara

Automaticamente quando você menciona GSAP, GreenSock, ScrollTrigger, SplitText, timeline, parallax, animação de scroll, revelação de texto, seções fixadas (pin), transições de página, animação de SVG, ou pede movimento "premium", "cinematográfico" ou "estilo Awwwards", mesmo sem citar GSAP. Também dispara para revisar ou corrigir código GSAP existente.

## Exemplos de pedidos

| Pedido | O que a skill faz |
|---|---|
| "Crie uma landing page para um estúdio de design com animações GSAP de alto nível" | Escreve um briefing de coreografia, monta a página com hero em máscara de texto, reveals por scroll variados e versão para `prefers-reduced-motion` |
| "Quero uma seção que fixa na tela e conta uma história enquanto rolo" | Timeline com `scrub` + `pin` (exemplo 02) |
| "Anime este SVG como se fosse desenhado ao rolar" | DrawSVG + MotionPath com ScrollTrigger |
| "Filtro de portfólio com transição suave entre layouts" | Flip (exemplo 03) |
| "Meu ScrollTrigger está desalinhado / o React anima duas vezes" | Usa o playbook de debug e `useGSAP`/`context.revert()` |
| "Integre GSAP com Next.js e Lenis" | `frameworks.md` + `scrolltrigger.md` |

Dica: informe **assunto, público e referência visual** (ex.: "marca de café especial, clima artesanal, sem exagero"). A skill usa isso para escolher o tipo de movimento, não só o efeito.

## Princípios embutidos

1. **Coreografia antes do código:** um momento principal, o resto discreto.
2. **Só transform/opacity:** desempenho fluido; Flip para mudanças de layout.
3. **Tokens de movimento:** durações e eases definidos num só lugar.
4. **Acessibilidade:** `prefers-reduced-motion` sempre tratado; conteúdo nunca preso em estado oculto.
5. **Limpeza:** `gsap.context`, `matchMedia` e `useGSAP` evitam vazamentos e animações duplicadas.
6. **Fatos atualizados:** GSAP 3.15.x estável; **todos os plugins são gratuitos** (inclusive SplitText, MorphSVG, ScrollSmoother). A 4.0 está em beta e não é usada por padrão.

## Como testar os exemplos

Abra qualquer arquivo de `assets/examples/` no navegador (precisa de internet para o CDN e fontes). Ajuste os valores e veja o efeito:

- **01:** objeto `MOTION` no topo (ease/duração), `stagger` do título, `timeScale` do marquee.
- **02:** `end: "+=" + innerHeight * 3.5` (quanto scroll a rota consome), `scrub: 1` (suavização).
- **03:** objeto `FLIP` (duração, ease, stagger).

Os três foram testados em Chromium sem erros de console, incluindo rolagem, filtro e troca de layout.

## Como evoluir a skill

- Adicione receitas em `references/recipes.md` (ex.: carrossel Draggable, cursor com mix-blend).
- Para um estilo de marca fixo, crie `references/brand-motion.md` com seus eases/durações e cite-o no SKILL.md.
- Se a GSAP 4 virar estável, atualize a seção "Current facts" do SKILL.md.
- Peça ao Claude: "melhore a skill gsap-animations com estes novos casos" e envie exemplos que ficaram abaixo do esperado.

## Limitações

- Nos exemplos, as fontes vêm do Google Fonts; sem internet o navegador usa fontes de reserva.
- Efeitos pesados (blur grande, blend-mode em tela cheia) podem exigir simplificação em celulares fracos; o checklist cobre isso.
- Páginas publicadas como artefato só aceitam scripts de hosts aprovados (jsDelivr, cdnjs); os exemplos já usam jsDelivr com versão fixa.
