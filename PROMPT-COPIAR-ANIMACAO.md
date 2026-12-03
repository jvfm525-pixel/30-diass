# Prompt: copiar exatamente uma animação de referência

Cole isto numa sessão nova junto com o vídeo/GIF de referência:

---

Vou te mandar um vídeo de referência. Quero que você **copie exatamente essa animação E o estilo visual dela** em HyperFrames, quadro a quadro, sem inventar nada.

**Estilo:** neste vídeo, ignore o estilo padrão do canal (blocos tipo Roblox do PROMPT-VIDEO.md). Use o estilo da referência: traço (espessura e cor do contorno), tipo de sombreamento (chapado, cel-shading, gradiente), proporções dos personagens, formato de olhos/boca/cabelo, textura, paleta, iluminação, fundo, granulação e efeitos (brilho, linhas de velocidade, tremida). Antes de animar, faça UMA folha “original × nosso” do personagem e do cenário parados e ajuste até o estilo bater.

**Ferramenta:** use a skill `/reverse-any-video` (e `/hyperframes` para o contrato de render). Comece por `using-superpowers`.

**1. Medir antes de construir**
- Extraia duração, fps, resolução e proporção exatas do arquivo (ffprobe).
- Tire um quadro a cada 0,25 s e monte UMA folha em grade pequena para estudar (não leia quadro por quadro).
- Anote, com tempo em segundos: cada corte, cada entrada/saída de elemento, movimento de câmera (zoom, pan, giro), e o easing de cada movimento (linear, ease-out, mola, pulo).

**2. Copiar fielmente**
- Mesma composição: posição, tamanho e ordem das camadas de cada elemento.
- Mesmas cores (pegue o hex direto dos pixels do quadro), mesmas fontes (ou a mais parecida), mesmos contornos e sombras.
- Mesmo timing: cada evento no mesmo segundo do original (tolerância de 1 quadro).
- Mesmo movimento: trajetória, velocidade, exagero (squash/stretch, overshoot, tremida) iguais.
- Personagens: mesma pose, expressão e animação de boca/olhos em cada momento.
- Não “melhorar”, não simplificar, não trocar nada. Se não der para reproduzir algo, me diga o quê e por quê.

**3. Conferir contra o original**
- Gere snapshots nos mesmos tempos do original e monte UMA folha lado a lado “original × cópia”.
- Corrija tudo que divergir (posição, cor, tempo, easing) e repita até bater.
- Rode `npm run check` sem erros.
- Revise o vídeo inteiro (quadro a cada 0,5 s): sem chão faltando, objeto voando, pose estranha, câmera dentro de objeto, luz estourada.

**4. Entregar**
- Renderize o MP4 na mesma resolução e fps do original.
- Me mande o MP4 + a folha comparativa final + lista curta do que não ficou idêntico (se houver).

Modo econômico: respostas curtas, no máximo 1 folha de prévia por etapa.
