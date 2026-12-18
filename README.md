# Autoconstelação com bonecos

Página interativa de **autorreflexão** inspirada na constelação familiar: você escolhe um tema, responde algumas perguntas, posiciona bonecos (em 2D ou 3D) num campo de chão, mesa ou água, observa a leitura do campo, experimenta movimentos e frases, e guarda um diário.

> **Aviso:** é só para autorreflexão. Não é terapia, não é diagnóstico e não tem base científica. Em sofrimento intenso ou risco, procure ajuda: CVV 188 (24 h), SAMU 192, emergência 190.

## Como abrir

- **Página:** depois que o GitHub Pages estiver ligado, ela fica em `https://fvs7.github.io/autoconstelacao/`.
- **Local:** baixe `index.html` e abra no navegador (Chrome, Edge, Firefox ou Safari, no celular ou no PC).

## Detalhes técnicos

- Um único arquivo `index.html`, sem build e sem servidor.
- O 3D usa [three.js](https://threejs.org) 0.160 carregado do jsDelivr. Se o aparelho não tiver WebGL ou o CDN falhar, a página volta para o 2D.
- Os dados (rascunho e diário) ficam só no `localStorage` do navegador. Nada é enviado para servidor.
- Inclui triagem de segurança: algumas respostas e palavras de risco interrompem o exercício e mostram contatos de ajuda.
