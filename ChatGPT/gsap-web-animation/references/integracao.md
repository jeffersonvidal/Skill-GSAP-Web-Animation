# Integração e verificação

## JavaScript simples

Inicialize depois que os elementos existirem. Guarde a função de limpeza para navegação parcial e componentes desmontáveis.

```js
import { gsap } from "gsap";

export function montar(root) {
  const mm = gsap.matchMedia();
  mm.add("(prefers-reduced-motion: no-preference)", () => {
    gsap.from(root.querySelectorAll(".item"), {
      y: 20, opacity: 0, duration: 0.55, stagger: 0.08, ease: "power2.out"
    });
  });
  return () => mm.revert();
}
```

O HTML deve estar visível por padrão. Em interfaces com navegação parcial, chame a limpeza antes de remover o componente. Evite esconder conteúdo permanentemente em CSS esperando a inicialização.

## React

Instale `gsap` e `@gsap/react`. Use o hook no componente cliente, com escopo e dependências adequadas. Em Next.js, coloque o componente interativo sob uma fronteira `"use client"`. Não leia `window` durante renderização no servidor.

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
      gsap.from(".intro-title", { y: 24, opacity: 0, duration: 0.7 });
    });
    return () => mm.revert();
  }, { scope: root });
  return <section ref={root}><h1 className="intro-title">Coleção</h1></section>;
}
```

Para animações criadas em eventos posteriores, use `contextSafe` do hook e remova listeners quando necessário. Para dependências que exigem reconstrução, avalie `revertOnUpdate: true`. Teste montagens repetidas em Strict Mode.

## Vue e Svelte

Inicialize após montagem no cliente. No Vue, use `onMounted` e `onBeforeUnmount`. No Svelte, use `onMount` com função de limpeza síncrona. Guarde um contexto `gsap.context` limitado ao elemento raiz e chame `revert()` ao desmontar. Em SvelteKit, evite acesso ao DOM durante SSR.

## Scroll

Registre ScrollTrigger. Defina o contêiner real de rolagem e os limites `start` e `end`. Em animação com `scrub`, o progresso acompanha o scroll. Reserve espaço para elementos fixados e teste o comportamento em telas pequenas. Após fontes, imagens ou mudanças de layout que alterem medidas, use `ScrollTrigger.refresh()` quando o layout estiver pronto. Limpe triggers na desmontagem.

## Interação e acessibilidade

Use botões semânticos, foco visível e estados como `aria-expanded` quando aplicável. Garanta operação por teclado e toque. Para movimento reduzido, mostre o estado final ou uma transição discreta que preserve a informação. Não dependa de hover para ações essenciais. Evite flashes rápidos e bloqueio de rolagem.

## Inspeção

1. Execute build e testes existentes. Confira console e erros de importação.
2. Observe a animação em desktop e celular, inclusive ao interromper e repetir.
3. Teste teclado, preferência de movimento reduzido e navegação entre páginas.
4. Inspecione desempenho com ferramentas do navegador. Reduza camadas, efeitos e frequência de callbacks se necessário.
