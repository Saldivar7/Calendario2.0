# Gestão de Eventos & Brindes — app de computador

O aplicativo é a página `calend_rio_de_eventos_brindes.html` rodando dentro de
uma janela própria do Electron, sem navegador e sem internet.

## Rodar no computador

```bash
npm install
npm start
```

## Gerar o instalador

```bash
npm run dist:win     # instalador .exe (Windows)
npm run dist:mac     # .dmg (precisa rodar no macOS)
npm run dist:linux   # AppImage
```

Os arquivos ficam em `dist/`. O instalador do Windows precisa ser gerado em
Windows (ou Linux com Wine); o do macOS só em macOS.

## Onde ficam os dados

Eventos, brindes e configurações ficam salvos na máquina do usuário
(`localStorage` do próprio app), então continuam lá ao fechar e reabrir.
Use **Gráficos & Fechamento Anual → exportar CSV** para levar os dados para
fora. Desinstalar o app remove esses dados.

## Estrutura

- `electron/main.js` — janela do app (menu, link externo no navegador,
  instância única).
- `calend_rio_de_eventos_brindes.html` — a aplicação inteira (interface e
  lógica), servida também como versão web.
- `vendor/` — Tailwind, Chart.js, Font Awesome e a fonte Inter baixados
  localmente, para o app abrir sem internet.
