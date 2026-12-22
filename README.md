# GSAP Web Animation

Skill em português para orientar o ChatGPT, o Codex e Claude Code na criação, integração e revisão de animações web com GSAP. O pacote reúne instruções reutilizáveis, referências de APIs, receitas de código e uma galeria interativa.

## ChatGTP

## Sumário

1. [Características](#características)
2. [Funcionalidades](#funcionalidades)
3. [Arquivos do pacote](#arquivos-do-pacote)
4. [Instalação no ChatGPT](#instalação-no-chatgpt)
5. [Instalação no Codex](#instalação-no-codex)
6. [Como utilizar](#como-utilizar)
7. [Exemplos de implementação](#exemplos-de-implementação)
8. [Galeria interativa](#galeria-interativa)
9. [Ajustes e boas práticas](#ajustes-e-boas-práticas)
10. [Solução de problemas](#solução-de-problemas)
11. [Fontes e licença](#fontes-e-licença)

## Características

- **Direção visual** — orienta a escolha de ritmo, duração, amplitude e aceleração conforme a identidade do projeto.
- **Integração com projetos existentes** — considera a estrutura, as dependências e as convenções do site.
- **Recursos avançados** — mapeia o núcleo GSAP e os principais plugins, com links para consultar a API da versão utilizada.
- **Acessibilidade** — recomenda movimento reduzido, navegação por teclado, conteúdo legível e alternativas a interações por arraste.
- **Desempenho** — orienta o uso de transforms e opacidade quando apropriado, a limpeza de animações e a avaliação de custos de renderização.
- **Exemplos reutilizáveis** — inclui receitas para entradas, rolagem, texto, SVG, layout e ponteiro, além de uma galeria para experimentar efeitos.
- **Frameworks** — inclui orientações para JavaScript, React, Vue e Svelte, com atenção ao ciclo de vida e à renderização no servidor.

A skill é um conjunto de instruções para a IA. Para executar uma animação no navegador, o projeto web precisa carregar a biblioteca GSAP e os plugins utilizados.

## Funcionalidades

| Área | Recursos | Aplicações |
|---|---|---|
| Animação básica | `to`, `from`, `fromTo`, `set` | Entradas, saídas e mudanças de estado |
| Sequências | Timeline, labels, stagger, keyframes | Cenas com elementos coordenados |
| Rolagem | ScrollTrigger, ScrollSmoother, ScrollTo | Parallax, cenas fixadas e navegação |
| Tipografia | SplitText, TextPlugin, ScrambleText | Revelação de letras e linhas, troca de texto |
| SVG | DrawSVG, MorphSVG, MotionPath | Desenho de traços, transformação de formas e trajetórias |
| Interface | Flip, Draggable, Inertia, Observer | Reorganização de cartões, arraste e gestos |
| Física e curvas | Physics2D, PhysicsProps, CustomEase, EasePack | Movimento com velocidade, aceleração e curvas personalizadas |
| Renderização | PixiPlugin, EaselPlugin | Integrações com PixiJS e EaselJS |
| Desenvolvimento | GSDevTools, useGSAP | Inspeção de timelines e integração React |

Os recursos são escolhidos conforme a tarefa. A lista de plugins e as APIs podem evoluir. Consulte a documentação oficial para requisitos e opções específicos.

## Arquivos do pacote

```text
README.md
guia-de-uso.md
galeria.html
gsap-web-animation/
  SKILL.md
  references/
    recursos.md
    integracao.md
    receitas.md
  assets/
    galeria.html
```

- `README.md` explica o pacote e sua utilização.
- `guia-de-uso.md` traz uma consulta rápida e exemplos de pedidos.
- `galeria.html` pode ser aberta diretamente no navegador.
- `SKILL.md` contém as instruções principais e a descrição usada para identificar a skill.
- `references/recursos.md` relaciona APIs e plugins.
- `references/integracao.md` explica integração, limpeza e verificações.
- `references/receitas.md` contém trechos de código adaptáveis.
- `assets/galeria.html` mantém uma cópia da galeria dentro da skill.

## Instalação no ChatGPT

1. Extraia o ZIP completo em uma pasta do computador.
2. No ChatGPT, abra **Plugins → Skills**, se a opção estiver disponível.
3. Selecione **Add → Upload from your computer**.
4. Envie a skill da pasta `gsap-web-animation` conforme o formato aceito pela interface. Se ela solicitar um ZIP da skill, compacte essa pasta com `SKILL.md` na raiz da pasta interna.
5. Revise o conteúdo e conclua a instalação apresentada pelo ChatGPT.
6. Abra uma conversa e peça uma tarefa com GSAP. Se houver um seletor de skills, escolha **gsap-web-animation**.

O ZIP completo também inclui documentos externos à pasta da skill. Para uma tela que aceite somente uma skill, envie apenas `gsap-web-animation`. A disponibilidade depende do plano, da superfície e das permissões do workspace. Consulte o [guia oficial de skills no ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

Se a opção de upload não estiver disponível, você pode fornecer `SKILL.md` e as referências relevantes na conversa como material de apoio. Isso não instala a skill permanentemente.

## Instalação no Codex

Para disponibilizar a skill no seu ambiente, copie a pasta `gsap-web-animation` para `~/.codex/skills/`. Para uso restrito a um projeto, coloque-a em `.agents/skills/` na raiz do projeto.

No Windows, um caminho de exemplo é

```text
C:\Users\SeuUsuario\.codex\skills\gsap-web-animation\SKILL.md
```

Reabra a sessão se necessário. Use `$gsap-web-animation` no pedido ou descreva uma tarefa de animação GSAP para permitir a seleção automática.

## Como utilizar

Descreva o objetivo visual, o projeto e o comportamento desejado. Informe a tecnologia, a seção, o gatilho e as restrições relevantes. Se houver arquivos existentes, disponibilize-os ao assistente para integração.

### Criar uma página

> Use a skill GSAP Web Animation para criar uma landing page de arquitetura em React. Revele o título em linhas, anime a entrada das imagens e crie uma seção com progresso por rolagem. Inclua movimento reduzido e explique como executar.

### Melhorar uma interface existente

> No meu projeto, anime a troca entre grade e lista com Flip. Preserve o foco do teclado e permita alternar rapidamente. Verifique a compilação.

### Criar uma animação SVG

> Use DrawSVG para desenhar meu logotipo e MorphSVG para transformar duas formas. Mostre os arquivos necessários e como ajustar a duração.

### Revisar uma implementação

> Revise as animações GSAP existentes. Verifique limpeza ao desmontar, seletores globais, desempenho e preferência por movimento reduzido. Informe os testes executados.

## Exemplos de implementação

Os exemplos abaixo pressupõem um projeto com bundler JavaScript. Instale GSAP no projeto

```sh
npm install gsap
```

### Entrada sequencial

Com elementos `#hero .title`, `#hero .copy` e `#hero .action` presentes no DOM, execute

```js
import { gsap } from "gsap";

const mm = gsap.matchMedia();
mm.add("(prefers-reduced-motion: no-preference)", () => {
  const tl = gsap.timeline({ defaults: { ease: "power2.out" } });
  tl.from("#hero .title", { y: 32, opacity: 0, duration: 0.75 })
    .from("#hero .copy", { y: 16, opacity: 0, duration: 0.55 }, "-=0.4")
    .from("#hero .action", { y: 10, opacity: 0, duration: 0.4 }, "-=0.25");
});
// Ao remover a seção, execute mm.revert().
```

O valor negativo na posição sobrepõe a animação ao final da anterior. Sem preferência por movimento, a sequência é executada. Com movimento reduzido, o conteúdo permanece no estado normal do HTML.

### Progresso por rolagem

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

const mm = gsap.matchMedia();
mm.add("(prefers-reduced-motion: no-preference)", () => {
  gsap.to(".scene-art", {
    xPercent: 20,
    ease: "none",
    scrollTrigger: {
      trigger: ".scene",
      start: "top bottom",
      end: "bottom top",
      scrub: 0.6
    }
  });
});
// Na desmontagem, execute mm.revert().
```

O progresso acompanha a posição da seção na janela. Ajuste `start` e `end` para definir o intervalo. `scrub: 0.6` adiciona um tempo de aproximação ao progresso da rolagem.

### React

Instale o hook junto com GSAP

```sh
npm install gsap @gsap/react
```

```jsx
"use client";
import { useRef } from "react";
import { gsap } from "gsap";
import { useGSAP } from "@gsap/react";
gsap.registerPlugin(useGSAP);

export function Intro() {
  const root = useRef(null);
  useGSAP(() => {
    const mm = gsap.matchMedia();
    mm.add("(prefers-reduced-motion: no-preference)", () => {
      gsap.from(".title", { y: 24, opacity: 0, duration: 0.7 });
    });
    return () => mm.revert();
  }, { scope: root });
  return <section ref={root}><h1 className="title">Coleção</h1></section>;
}
```

O escopo limita a busca por `.title` ao componente. Em aplicações com renderização no servidor, execute a inicialização no cliente. Consulte `references/integracao.md` para Vue e Svelte.

## Galeria interativa

Abra `galeria.html` no navegador com conexão à internet. A página carrega GSAP 3.13.0 e plugins pelo CDN jsDelivr. Se o carregamento falhar, verifique a conexão e as restrições de rede.

| Experiência | Como experimentar |
|---|---|
| Entrada em sequência | Clique em Reproduzir para observar os cartões |
| Texto | Reproduza a revelação dos caracteres com SplitText |
| Desenho SVG | Reproduza o traçado com DrawSVG |
| Transformação | Alterne as formas com MorphSVG |
| Trajetória | Reproduza o movimento do ponto ao longo da curva |
| Layout | Alterne a distribuição dos blocos com Flip |
| Rolagem | Role a página para observar a barra com ScrollTrigger |

Ative **Reduzir movimento** para experimentar a apresentação alternativa. O arquivo HTML contém o CSS e o JavaScript da demonstração para consulta e adaptação.

## Ajustes e boas práticas

| Parâmetro | Efeito |
|---|---|
| `duration` | Duração em segundos |
| `ease` | Curva de aceleração, como `power2.out` |
| `stagger` | Intervalo ou distribuição entre elementos |
| `x`, `y`, `scale`, `rotation` | Deslocamento, escala e rotação |
| `opacity`, `autoAlpha` | Transparência e, no segundo caso, visibilidade |
| `start`, `end`, `scrub` | Intervalo e acompanhamento da rolagem |
| `pin` | Fixação temporária de um elemento durante a rolagem |

Comece com movimentos curtos e observe o resultado em telas diferentes. Preserve conteúdo visível quando JavaScript estiver indisponível. Use `gsap.context()` ou `gsap.matchMedia()` para organizar a limpeza, conforme a integração. Remova listeners criados manualmente.

Para verificar uma entrega, execute os testes e a compilação do projeto, observe o console e teste teclado, telas pequenas, interrupções e movimento reduzido. Em cenas de scroll, confira medidas após carregamento de imagens e fontes.

## Solução de problemas

- **A skill não aparece** — confira se a pasta contém `SKILL.md`, se está no local correto e se a conta tem acesso ao recurso. Reabra a sessão quando necessário.
- **Plugin não reconhecido** — confira a versão instalada, o caminho de importação e o registro com `gsap.registerPlugin()`.
- **Nada anima** — confira se os elementos existem quando a animação é inicializada e se a preferência por movimento reduzido está ativa.
- **Rolagem desalinhada** — confira o contêiner de scroll, mudanças de layout e a necessidade de `ScrollTrigger.refresh()` após as medidas estabilizarem.
- **Animações duplicadas** — revise a montagem e a limpeza do componente, incluindo listeners e triggers.
- **Galeria sem efeitos** — confira acesso ao CDN e mensagens no console do navegador.

## Fontes e licença

- [Documentação GSAP](https://gsap.com/docs/v3/)
- [Lista de plugins](https://gsap.com/docs/v3/Plugins/)
- [Instalação GSAP](https://gsap.com/docs/v3/Installation/)
- [Integração React](https://gsap.com/resources/React/)
- [Licença GSAP](https://gsap.com/standard-license/)

GSAP é uma biblioteca de terceiros. Consulte a licença vigente e suas restrições antes de distribuir um produto. Este pacote contém instruções e exemplos próprios e carrega a biblioteca da galeria por CDN.

## Claude Coda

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
