# Galeria — Symmetry

Galeria de imagens, plantas, vídeo, diferenciais e andamento de obra para injeção no 3DVista, hospedada no AWS S3.

- **Repositório:** https://github.com/LuizUltratour/rsf-symmetry.git
- **S3:** `s3://skylineip/Tour Virtual/rsf/galeria-symmetry/`
- **Base pública:** `https://skylineip.s3.sa-east-1.amazonaws.com/Tour+Virtual/rsf/galeria-symmetry/`
- **Tema:** preto e dourado (`#D1A749`), fundo `assets/bg.png`, logo `assets/logo.png`, botões `assets/{close,voltar,proximo}-{normal,hover}.png`

## Estrutura

```
index.html            galeria de imagens e plantas (?mode=imagens | plantas)
video-gallery.html    vídeo (assets/video/videoplayback.mp4)
galeria-360.html      360° (aguarda panoramas)
diferenciais.html     lazer, serviços e metragens
obras.html            andamento da obra (atualizar DATA e GERADO_EM a cada medição)
inject.js             loader para o 3DVista
assets/
  imagens/  plantas/  masterplan/  video/   originais (6000 px)
  thumbs/   gerado (900 px)   — grade
  large/    gerado (2560 px)  — lightbox
```

O S3 diferencia maiúsculas e minúsculas: os caminhos no código precisam ser idênticos aos nomes das pastas e arquivos. Imagens e vídeo não vão para o Git (só `assets/logo.png`); ficam no S3.

## Plantas

Submenus: Implantação · Tipo 01/05 · Tipo 02/04 · Tipo 03 · Tipo 06 · Decorados. Em cada tipo: planta humanizada, perspectiva (living) e planta ampliada, lado a lado.
## Adicionar imagem

1. Coloque o original em `assets/imagens/` ou `assets/plantas/`.
2. Rode `./generate_thumbs.ps1` (ou `python generate_thumbs.py`). Ele grava em `thumbs/` e `large/` com o mesmo caminho.
3. Acrescente uma linha em `index.html`:

```js
add('lazer', 'lz-piscinas', 'Título', 'imagens/arquivo.jpg');
plant('pl-58', 'Título', 'plantas/arquivo.jpg');            // planta humanizada
render('pl-58', 'Título', 'plantas/arquivo.jpg', '58 m²');  // perspectiva, no mesmo submenu
```

4. Rode `./deploy.ps1` (`-QuickHtml` atualiza só `index.html` e `inject.js`). O deploy não apaga arquivos já publicados.

## 3DVista

```js
(function(){
  var s = document.createElement('script');
  s.src = 'https://skylineip.s3.sa-east-1.amazonaws.com/Tour+Virtual/rsf/galeria-symmetry/inject.js?v=' + Date.now();
  document.head.appendChild(s);
})();
```

Chamadas: `GaleriaImagens(1)`, `GaleriaPlantas(1)`, `AbrirGaleriaVideos(1)`, `AbrirDiferenciais(1)`, `Galeria360(1)`, `AbrirObras(1)` (use `0` para fechar).

## Pendências

- Logo: `assets/logo.png` é o antigo (117×26 px) — substituir por versão em alta.
- Panoramas 360° (`assets/360/web/` e `assets/thumbs/360/`) e vídeo.
- Andamento da obra: dados até set/2026 em `obras.html`.
