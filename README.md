# App de rabisco

App de desenho digital com canvas infinito, que roda direto no navegador. É um único arquivo HTML, sem instalação e sem servidor.

## Como usar

Abra o `index.html` no Chrome, Edge ou Firefox. Também funciona em qualquer hospedagem estática, como o GitHub Pages.

Foi pensado para PC com mesa digitalizadora ou display de caneta (pressão e ponta de borracha), mas também funciona com mouse e toque.

## O que tem

- Canvas infinito com pan e zoom
- Pincéis com pressão: caneta, nanquim, redondo, redondo macio, opacidade, lápis, marcador, pena, aerógrafo e carvão
- Sensibilidade da pressão ajustável e medidor de pressão ao vivo
- Borracha, camadas (opacidade, ocultar, reordenar, mesclar), desfazer e refazer
- Seleção retangular e laço que recorta a área: mover, redimensionar, recolorir, duplicar, copiar e colar
- Seletor de cor com conta-gotas e cores recentes
- Vários desenhos salvos automaticamente no `localStorage` do navegador
- Exportação em PNG e JPG, e projeto `.json` com as camadas

## Atalhos

| Ação | Tecla |
| --- | --- |
| Seleção, laço, pincel, borracha, mover | V, L, B, E, H |
| Pincéis | 1 a 9 |
| Espessura | [ e ] |
| Cor, conta-gotas | C, I (ou Alt+clique) |
| Desfazer, refazer | Ctrl+Z, Ctrl+Shift+Z |
| Mover a tela | Espaço + arrastar, ou botão do meio |
| Zoom | roda do mouse, + e − |
| Enquadrar o desenho, 100% | F, 0 |
| Painel de camadas, nova camada | K ou F7, N |
| Esconder ou mostrar todos os menus | Tab |

## Armazenamento

Os desenhos ficam só no navegador em que foram feitos. O espaço é de cerca de 5 MB, e limpar os dados do site apaga tudo. Para guardar uma cópia ou levar para outro navegador, use Exportar → Projeto.
