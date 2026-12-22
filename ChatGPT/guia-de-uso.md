# Guia de uso · GSAP Web Animation

Esta skill orienta o ChatGPT a planejar, implementar e revisar animações GSAP em sites. O pacote inclui instruções, referências técnicas, receitas e uma galeria interativa.

## Instalar no ChatGPT

1. Abra **Plugins → Skills** no ChatGPT.
2. Selecione **Add → Upload from your computer**, quando disponível.
3. Escolha `gsap-web-animation.zip` e conclua a revisão apresentada pelo ChatGPT.
4. Abra uma conversa e peça uma animação com GSAP. Se a interface oferecer seleção de skills, selecione **gsap-web-animation**.

A disponibilidade depende do plano, da superfície e das permissões do workspace. Se o envio não aparecer, consulte o administrador ou use o conteúdo de `SKILL.md` e das referências como material de apoio na conversa. Consulte o [guia oficial do ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

## Usar no Codex

Extraia a pasta `gsap-web-animation` do ZIP para `~/.codex/skills/` ou para `.agents/skills/` na raiz do projeto. O arquivo deve ficar em `gsap-web-animation/SKILL.md`. Reabra a sessão se a skill ainda não aparecer. Invoque com `$gsap-web-animation` ou descreva a tarefa.

## Exemplos de pedidos

### Site institucional

> Use a skill GSAP Web Animation para criar uma página de lançamento de uma marca de arquitetura. Faça uma entrada editorial com título em linhas, imagens reveladas por máscaras e transições discretas. Preserve a navegação por teclado e movimento reduzido.

### Portfólio com rolagem

> No meu projeto React, crie uma seção de portfólio com ScrollTrigger, progresso ligado à rolagem e uma cena fixada no desktop. Em celulares, use uma apresentação vertical. Inclua limpeza ao desmontar e teste a compilação.

### Interação de produto

> Use Flip para animar a troca entre a lista e a grade de produtos. Preserve o foco, permita alternar rapidamente e mostre como ajustar a duração.

### SVG e identidade

> Anime o desenho do meu logotipo com DrawSVG e crie uma transformação com MorphSVG entre duas formas. Verifique a geometria intermediária e ofereça uma versão estática.

### Revisão

> Revise as animações GSAP existentes deste projeto. Identifique problemas de desempenho, seletores globais e vazamentos de listeners. Corrija os problemas encontrados e informe os testes realizados.

## Experimentar os efeitos

Abra `galeria.html` no navegador. A galeria precisa de conexão para carregar GSAP e os plugins pelo CDN. Use os botões para reproduzir os seis efeitos e role a página para observar ScrollTrigger. A opção **Reduzir movimento** permite conferir o comportamento alternativo. O código HTML contém os exemplos que você pode adaptar.

## O que a skill cobre

| Técnica | Uso típico |
|---|---|
| Tweens, timelines e stagger | Entradas, sequências e grupos |
| ScrollTrigger, ScrollSmoother, ScrollTo | Narrativa por rolagem e navegação |
| SplitText, TextPlugin, ScrambleText | Tipografia e texto dinâmico |
| DrawSVG, MorphSVG, MotionPath | Traços, formas e trajetórias |
| Flip, Draggable, Inertia, Observer | Layouts e interação |
| Physics2D, PhysicsProps, curvas personalizadas | Movimento com velocidade e aceleração |
| PixiPlugin, EaselPlugin | Integração com renderizadores |
| GSDevTools | Inspeção durante desenvolvimento |

Os recursos são selecionados conforme o projeto. A skill orienta a consulta à documentação oficial para APIs e plugins novos. A cobertura inclui as famílias de recursos do GSAP, com receitas representativas e links de referência. Não há uma receita individual para cada combinação possível.

## Ajustes rápidos

Em um pedido, informe a tecnologia, a seção, o gatilho, a sensação desejada e as restrições. Por exemplo, “React, entrada ao abrir, movimento suave, duração curta, sem fixação em celular”. Para ajustar código, altere `duration`, `ease`, `stagger` e a distância dos transforms. Em cenas de scroll, ajuste `start`, `end` e `scrub`.

## Estrutura do pacote

- `SKILL.md` contém o fluxo principal.
- `references/recursos.md` mapeia APIs e plugins.
- `references/integracao.md` trata de frameworks, acessibilidade e testes.
- `references/receitas.md` traz trechos de código.
- `assets/galeria.html` é a demonstração interativa.

Para uso em produção, instale as dependências no projeto e confira a [instalação oficial](https://gsap.com/docs/v3/Installation/) e a [licença vigente](https://gsap.com/standard-license/). A galeria usa GSAP 3.13.0 como versão fixada para reproduzir os exemplos.
