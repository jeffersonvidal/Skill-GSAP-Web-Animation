# Recursos do GSAP

Consulte a [documentação oficial](https://gsap.com/docs/v3/) e a [lista de plugins](https://gsap.com/docs/v3/Plugins/) para a versão em uso. A lista evolui. Confirme exportações, requisitos e licença antes de integrar recursos novos.

## Núcleo

| Necessidade | Recurso |
|---|---|
| Entrada, saída, interpolação | `gsap.to`, `from`, `fromTo`, `set` |
| Sequência e sobreposição | `gsap.timeline`, posições relativas, labels e timelines aninhadas |
| Grupos | `stagger`, valores por função, `keyframes` |
| Curvas | `power1–4`, `sine`, `expo`, `back`, `elastic`, `bounce`, `steps(n)`, `none` |
| Controle | `play`, `pause`, `reverse`, `restart`, `progress`, `timeScale`, callbacks |
| Estado e ciclo de vida | `gsap.context`, `revert`, `gsap.matchMedia` |
| Dados e valores | `gsap.utils` como `toArray`, `clamp`, `mapRange`, `interpolate`, `snap`, `random`, `distribute` |
| Propriedades especiais | `autoAlpha`, transforms `x/y/scale/rotation`, `modifiers`, `snap`, atributos com `attr` |

## Plugins e extensões

| Recurso | Aplicação e cuidado |
|---|---|
| [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) | Entradas por viewport, `scrub`, `pin`, `snap`, pontos de início e fim. Use `ease: "none"` quando o progresso precisar ser linear. |
| [ScrollSmoother](https://gsap.com/docs/v3/Plugins/ScrollSmoother/) | Rolagem suavizada com efeitos de velocidade. Requer ScrollTrigger e estrutura apropriada de wrapper/content. Avalie impacto no navegador e na acessibilidade. |
| [ScrollToPlugin](https://gsap.com/docs/v3/Plugins/ScrollToPlugin/) | Anima navegação até uma posição. Preserve foco e links; evite conflito com CSS scroll-behavior. |
| [SplitText](https://gsap.com/docs/v3/Plugins/SplitText/) | Divide texto em linhas, palavras e caracteres. Considere fontes, redivisão responsiva, acessibilidade e `revert()`. |
| [TextPlugin](https://gsap.com/docs/v3/Plugins/TextPlugin/) e [ScrambleText](https://gsap.com/docs/v3/Plugins/ScrambleTextPlugin/) | Troca de texto e embaralhamento. Mantenha conteúdo legível e evite anunciar cada caractere. |
| [DrawSVG](https://gsap.com/docs/v3/Plugins/DrawSVGPlugin/) | Revela traços SVG. Precisa de stroke visível. |
| [MorphSVG](https://gsap.com/docs/v3/Plugins/MorphSVGPlugin/) | Interpola formas SVG compatíveis. Verifique correspondência de pontos e resultado intermediário. |
| [MotionPath](https://gsap.com/docs/v3/Plugins/MotionPathPlugin/) e MotionPathHelper | Move objetos em curvas. Use alinhamento e `autoRotate` conforme a geometria. Helper serve à edição. |
| [Flip](https://gsap.com/docs/v3/Plugins/Flip/) | Anima mudanças de layout entre estados capturados. Capture antes da alteração e anime depois. |
| [Draggable](https://gsap.com/docs/v3/Plugins/Draggable/) e [Inertia](https://gsap.com/docs/v3/Plugins/InertiaPlugin/) | Arraste com limites e inércia. Ofereça alternativa por teclado e verifique conflitos com gestos de rolagem. |
| [Observer](https://gsap.com/docs/v3/Plugins/Observer/) | Unifica sinais de roda, toque e ponteiro. Evite interceptar a rolagem nativa sem necessidade. |
| [Physics2D](https://gsap.com/docs/v3/Plugins/Physics2DPlugin/) e [PhysicsProps](https://gsap.com/docs/v3/Plugins/PhysicsPropsPlugin/) | Trajetórias e propriedades com velocidade e aceleração. Verifique limites e duração. |
| [CustomEase](https://gsap.com/docs/v3/Plugins/CustomEase/) | Curvas próprias. Registre e nomeie curvas reutilizáveis. |
| EasePack, CustomWiggle, CustomBounce | Curvas especiais como rough, slow e expoScale. Wiggle e Bounce dependem de CustomEase. Consulte a API de criação específica. |
| PixiPlugin e EaselPlugin | Integração com PixiJS e EaselJS. Confirme compatibilidade com a versão do renderizador. |
| GSDevTools | Inspeção de timelines durante desenvolvimento. Evite incluir na produção sem motivo. |
| [useGSAP](https://gsap.com/resources/React/) | Hook do pacote `@gsap/react` para integração com React e limpeza. |

## Instalação e licença

O guia oficial de [instalação](https://gsap.com/docs/v3/Installation/) indica o pacote público `gsap`. Para React, instale também `@gsap/react` se usar o hook. Verifique a licença vigente e eventuais restrições de uso em produtos concorrentes em [GSAP License](https://gsap.com/standard-license/). Não configure registros privados por suposição.

```js
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);
```

Em projetos com bundler, confirme o caminho de importação suportado pela configuração. Para scripts clássicos, carregue o núcleo antes dos plugins e registre-os. Fixe versões compatíveis e mantenha o lockfile.
