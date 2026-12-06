# EcoPlace

Site de apresentação do EcoPlace, o app para sua reciclagem. Em breve, começando por Maringá.

- Site: https://ecoplaceprojeto.github.io/EcoPlace.site/
- Instagram: [@ecoplace.mga](https://www.instagram.com/ecoplace.mga/)

## Arquivos

| Caminho | O que é |
| --- | --- |
| `index.html` | O site inteiro: textos, estilos e animações |
| `phone.js` | O modelo 3D do iPhone cinza |
| `img/marca/` | Logo, ícones da aba e a imagem de prévia do link (`previa.jpg`) |
| `img/telas/` | As telas do app em tamanho real (iPhone 3D e carrossel "As telas do EcoPlace") |
| `img/recursos/` | Celulares de cada seção de recurso e a imagem de destaque (4K) |
| `img/zoom/` | Seção "Chegue mais perto": `principal.jpg` (4K) e `detalhe-1` a `detalhe-4` |
| `img/galeria/` | As 12 imagens da galeria, de `01` a `12` |
| `img/beneficios/` | Fotos dos cartões de benefícios (veja o LEIA-ME da pasta) |

## Qualidade das imagens

As imagens não usam WebP. Telas e recortes estão em PNG (sem perda) e as montagens com fundo em JPEG de qualidade 95, até 3840 px (4K).
Cada imagem grande tem cópias menores com `-640`, `-1280` ou `-1920` no nome. O navegador escolhe sozinho a cópia que fica nítida na tela de quem visita: o celular baixa uma menor e o computador com tela 4K baixa a grande.

## Como trocar uma imagem

Envie a nova imagem para a mesma pasta com o mesmo nome do arquivo grande e apague as cópias menores dela (as que terminam em `-640`, `-1280` e `-1920`). Sem as cópias, o site usa o arquivo grande.

## Publicação

O site é publicado pelo GitHub Pages a partir da branch `main`, pasta `/ (root)`. Cada mudança enviada para a `main` aparece no site em alguns minutos.
