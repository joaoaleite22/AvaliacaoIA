# AvaliacaoIA

Este repositório reúne projetos de front-end e back-end. Para abrir e testar o
cardápio Bella Itália no computador, siga o guia rápido abaixo. **Não é
necessário iniciar um back-end para testar a interface:** o fluxo de pedidos é
demonstrativo e não salva nem envia pedidos.

## Abrir e testar o cardápio

### O que você precisa

- Node.js e npm instalados.
- Uma conexão com a internet para instalar as dependências na primeira execução.

### Passo a passo

Execute os comandos abaixo no PowerShell, a partir da pasta principal
`AvaliacaoIA`:

1. Na primeira vez, instale as dependências do front-end:

   ```powershell
   npm --prefix frontend install
   ```

2. Inicie o servidor local:

   ```powershell
   npm run frontend:dev
   ```

3. Com o terminal ainda aberto, acesse
   [http://127.0.0.1:8080/](http://127.0.0.1:8080/).

No cardápio, você pode adicionar produtos, alterar quantidades e confirmar um
pedido de demonstração. Para encerrar o servidor, volte ao terminal e pressione
`Ctrl+C`.

Se preferir, abra a [versão publicada do Bella Itália](https://bella-italia-order-simulator.lovable.app);
ela não exige instalação local.

## Comandos de validação do front-end

Execute na pasta principal, com as dependências instaladas:

```powershell
npm run frontend:test
npm run frontend:build
npm run frontend:lint
```

## Serviços de back-end (opcionais)

Os serviços abaixo são independentes da interface. Inicie-os apenas se quiser
testá-los separadamente; cada serviço deve permanecer rodando em seu próprio
terminal.

### API demonstrativa do Bella Itália

Esta API usa dados em memória e não precisa de banco de dados. Na primeira
execução, instale suas dependências e depois inicie o serviço:

```powershell
npm --prefix backend/bella-italia-api ci
npm run api:dev
```

A API ficará disponível em `http://127.0.0.1:3001`. Para executar seus testes,
use `npm run api:test`. Reiniciar a API apaga os pedidos demonstrativos da
memória. A interface do cardápio não está conectada a esta API.

### Back-end de referência

O projeto original de back-end requer uma instância PostgreSQL configurada.
Instale as dependências e inicie-o com:

```powershell
npm --prefix backend ci
npm run backend:dev
```

O comando `npm run backend:test` está disponível, mas depende do Jest, que não
está declarado atualmente nas dependências desse projeto.

## Onde estão os projetos

- `frontend/`: interface do cardápio Bella Itália.
- `backend/`: back-end de referência e API demonstrativa em
  `backend/bella-italia-api/`.
- `documentos/` e `prompts/`: documentos e prompts do projeto.

Para detalhes específicos, consulte os READMEs dentro das pastas de cada
projeto.
