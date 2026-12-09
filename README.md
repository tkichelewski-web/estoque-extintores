# Gerenciamento de estoque | Extintores

Dashboard de entradas, saídas e ajustes de estoque de extintores — Segurança do Trabalho | Usina Santa Adélia.

Os registros ficam na planilha Google (abas **Lancamentos** e **Frotas**), por meio do app da Web do Apps Script.
As fotos de avaria ficam na pasta **Extintores - Fotos de avaria** do Google Drive.

## Configuração

No `index.html`, a linha abaixo guarda o endereço do app da Web:

```js
const API_URL = 'https://script.google.com/macros/s/AKfycbzZRdNo2HgoWt9Dce5ju8REo6lIaa95Y1WyLreAAZvC4JYLWMgP6nl16_DwFwDKBuN1/exec';
```

já preenchida com o app da Web da planilha "Controle de Estoque de Extintores". Se reimplantar com uma URL nova, troque aqui.

Sem a URL configurada, a página abre em modo offline (os registros ficam só no navegador).
