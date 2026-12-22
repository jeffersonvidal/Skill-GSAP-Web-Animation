# Receitas de movimento

Os exemplos pressupõem elementos existentes no DOM e os plugins citados importados e registrados. Ajuste seletores, duração e amplitude ao projeto. Envolva a montagem e a limpeza conforme [integração](integracao.md).

## Entrada editorial

Uma sequência curta cria hierarquia entre título, descrição e ação. O parâmetro de posição `"<"` alinha o início ao trecho anterior.

```js
const intro = gsap.timeline({ defaults: { ease: "power2.out" } });
intro.from(".hero-title", { y: 32, opacity: 0, duration: 0.75 })
  .from(".hero-copy", { y: 16, opacity: 0, duration: 0.55 }, "-=0.4")
  .from(".hero-action", { y: 10, opacity: 0, duration: 0.4 }, "-=0.25");
```

## Cartões em sequência

```js
gsap.from(".card", {
  y: 24, opacity: 0, duration: 0.6, stagger: 0.09,
  scrollTrigger: { trigger: ".cards", start: "top 85%", once: true }
});
```

Para grades que entram em momentos distintos, avalie `ScrollTrigger.batch`. Use um trigger por grupo ou por elemento conforme o resultado desejado.

## Cena ligada à rolagem

```js
const scene = gsap.timeline({
  scrollTrigger: {
    trigger: ".scene", start: "top top",
    end: "+=120%", scrub: 0.6, pin: true
  }
});
scene.to(".scene-art", { xPercent: 25, rotation: 8, ease: "none" })
  .to(".scene-caption", { opacity: 0, ease: "none" }, 0.65);
```

Planeje a altura disponível e desative a fixação em telas pequenas ou com movimento reduzido. O ponto 0.65 acima é tempo da timeline em segundos.

## Texto em linhas

```js
const split = SplitText.create(".headline", { type: "lines", mask: "lines" });
gsap.from(split.lines, { yPercent: 100, duration: 0.8, stagger: 0.1, ease: "power3.out" });
// Na desmontagem, reverta a animação e chame split.revert().
```

Consulte as opções de redivisão automática da versão instalada ao animar linhas responsivas. Aguarde fontes quando elas afetarem as medidas.

## Desenho SVG

```js
gsap.from(".signature path", {
  drawSVG: "0%", duration: 1.4, stagger: 0.15, ease: "power1.inOut"
});
```

Use paths com `stroke` e `fill="none"`. Para transformação de formas, experimente `gsap.to(".shape", { morphSVG: "#target-shape", duration: 1 })` com MorphSVG.

## Trajetória

```js
gsap.to(".marker", {
  duration: 2, ease: "none",
  motionPath: { path: "#route", align: "#route", alignOrigin: [0.5, 0.5], autoRotate: true }
});
```

MotionPath exige atenção aos sistemas de coordenadas do SVG e do elemento. Teste em diferentes larguras.

## Reorganização com Flip

```js
function alternarLayout(grid) {
  const state = Flip.getState(grid.querySelectorAll(".tile"));
  grid.classList.toggle("expanded");
  return Flip.from(state, { duration: 0.6, ease: "power2.inOut", absolute: true });
}
```

A classe deve alterar o layout via CSS. Acione por botão e gerencie interrupções em cliques rápidos. Verifique se `absolute` afeta o fluxo do contêiner.

## Feedback de ponteiro

```js
const mover = gsap.quickTo(".halo", "x", { duration: 0.25, ease: "power3.out" });
function apontar(event) { mover(event.clientX); }
window.addEventListener("pointermove", apontar);
// Remova o listener e reverta a animação ao desmontar.
```

Aqui o halo precisa estar posicionado na origem da viewport e usar `pointer-events: none`. Restrinja a dispositivos com ponteiro preciso e respeite movimento reduzido.
