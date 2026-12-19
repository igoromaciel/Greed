# Greed Cam

Editor de fotos estilo vintage / câmera digital retrô (inspirado no Dazz Cam). Um único `index.html`, sem dependências — abra no navegador (desktop ou celular).

- **Tela de câmera:** visor ao vivo com o filtro aplicado, grade, linha de nível, zoom (26/35/52), exposição, temperatura, temporizador, flash, proporção e seletor de câmeras
- **Visor na GPU (WebGL):** filtro ao vivo fluido, em resolução cheia
- **Qualidade:** foto final de até ~16 MP (limite do canvas no Safari); botão para abrir a câmera nativa do iPhone (48 MP)
- **Selfie:** botão para salvar espelhada ou normal
- **Galeria no aparelho:** as fotos ficam guardadas (IndexedDB); selecione várias e exporte juntas (compartilhar/Salvar Imagens ou ZIP)
- **Entrada:** abrir foto, arrastar e soltar, ou tirar foto pela câmera
- **Estilos Pro (Canon G7X, Sony A7, Nikon Z, Leica M, Fuji X-T):** curva de tons com realces suaves, mixer de cores por faixa, nitidez
- **Câmeras estilo Dazz:** FXN R, FQS R, GRD R, OFM R (calibradas a partir de fotos de exemplo)
- **12 filtros:** D Classic, 1984, Fuji CCD, Kodak Gold, Polaroid, Descartável, VHS, Noir 400, Sépia 70s, Cross, Pôr do Sol, Lomo
- **Ajustes:** exposição, contraste, saturação, temperatura, matiz, desbotado, grão, bloom, vinheta, light leak, aberração cromática, poeira
- **Estilo dreamy/Y2K:** glitter, estrelas brilhantes, névoa pastel, texto em fonte pixel multicolorida, moldura Y2K e 5 filtros novos
- **Extras:** carimbo de data laranja, proporções (4:3, 1:1, 16:9…), molduras (borda, Polaroid, filme 35mm), comparar com original
- **Exportação:** JPG em alta resolução (até 2400px)

Para rodar: `python3 -m http.server` e abra `http://localhost:8000` (a câmera exige HTTPS ou localhost).

## Instalar no iPhone (PWA)

1. Publique a pasta em um endereço **HTTPS** (GitHub Pages, Hostinger, Netlify…). O iOS só instala PWA e libera a câmera via HTTPS.
2. Abra o endereço no **Safari** → botão Compartilhar → **Adicionar à Tela de Início**.
3. O app abre em tela cheia, com ícone próprio, e funciona offline depois da primeira abertura.

Ao publicar mudanças, aumente `CACHE` em `sw.js` (ex.: `greed-cam-v2`) para forçar a atualização.
