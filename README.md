# Provador 3D TKTR

Provador 3D de camiseta oversized para testar as estampas da TKTR (frente, costas e mangas) antes de produzir.

## Como abrir

A página carrega arquivos com `fetch`, então não funciona abrindo o `index.html` direto. Rode um servidor local na pasta:

```
python -m http.server 8765
```

e abra http://localhost:8765

## Arquivos

- `index.html`: o provador (three.js via jsDelivr)
- `camiseta.gltf.json`: modelo 3D da camiseta (glTF com a malha embutida)
- `normal.png`: relevo do tecido
- `camiseta.glb`: o mesmo modelo em formato binário

## Aviso sobre o modelo

O modelo 3D da camiseta é do theVestuário (modelo gratuito). Os termos de uso não foram confirmados. Uso interno apenas: não redistribuir nem usar em anúncios sem confirmar com o autor.
