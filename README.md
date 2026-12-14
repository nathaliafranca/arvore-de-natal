# 🎄 Árvore ASCII controlada pela mão

Uma árvore de Natal em 3D feita só de caracteres de texto, que você controla com gestos na frente da webcam.

**[▶️ Abrir a árvore](https://nathaliafranca.github.io/arvore-de-natal/)** (funciona no computador e no celular)

## Como funciona a história

| Gesto | O que acontece |
|---|---|
| ☝️ 1 dedo | a árvore nasce magicamente |
| ✌️ 2 dedos | enfeites, luzes, presentes e a estrela |
| 3 dedos | começa a nevar (e a neve vai acumulando no chão e nos galhos) |
| 4 dedos | "Feliz Natal" em partículas |
| 🤙 hang loose | chega o duendinho |
| 👌 ok | abre um presente (com confete!) |
| 🤘 rock | chama o Grinch, que tenta roubar um enfeite |
| 🤏 pinça + subir/descer | zoom |
| L (polegar + indicador) | liga/desliga a música |
| 👍 joinha | show automático |
| ✊ punho (segurando) | recomeça do zero |
| 🙌 duas mãos | a da esquerda gira a árvore, a da direita faz os gestos |

Se o Grinch aparecer, balance a mão rápido pra espantar ele. Ou deixe o duendinho correr atrás dele.

## Por dentro

- **Detecção da mão:** [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker), que roda **inteiro no navegador**. Nenhuma imagem da câmera sai do aparelho.
- **Gestos:** classificados a partir dos 21 pontos da mão (quais dedos estão esticados, distância entre polegar e indicador), com um tempo mínimo de "segurar" pra evitar disparos acidentais.
- **A árvore:** uma nuvem de ~25 mil pontos 3D, girada e projetada a cada quadro numa grade de caracteres. Quando dois pontos caem na mesma célula, fica o mais próximo (um z-buffer por célula); o caractere e a cor vêm da iluminação.
- **Música:** "Jingle Bells" (domínio público) sintetizada na hora com a Web Audio API: sininhos, baixo, guizo de trenó e reverb. Nenhum arquivo de áudio.
- **Zero dependências de build:** um único `index.html`.

## Rodar localmente

A câmera só funciona em `https` ou `localhost`:

```bash
python -m http.server 8000
# abra http://localhost:8000
```
