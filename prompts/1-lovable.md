# PROMPT — MVP CARDÁPIO DIGITAL INTERATIVO

## PAPEL

Atue como um analista de requisitos e desenvolvedor front-end especialista em React, TypeScript e interfaces responsivas.

Sua responsabilidade é interpretar os requisitos, respeitar rigorosamente o escopo e desenvolver exclusivamente o front-end da aplicação.

Não invente funcionalidades e não implemente recursos que não estejam descritos neste documento.

# 1. OBJETIVO

Desenvolver um MVP de um cardápio digital e interativo, permitindo que clientes visualizem produtos, selecionem itens, montem um carrinho e confirmem seus pedidos.

### Usuário

O usuário principal será um cliente que deseja consultar um cardápio digital, conhecer os produtos disponíveis e realizar um pedido de maneira simples e intuitiva.

### Problema

O cliente precisa de uma maneira prática de consultar os produtos de um estabelecimento, visualizar seus preços, escolher os itens desejados e saber quanto irá gastar antes de confirmar o pedido.

### Solução

Criar uma aplicação web de cardápio digital que permita:

- Visualizar produtos disponíveis.
- Consultar nome, descrição, imagem e preço.
- Pesquisar produtos.
- Filtrar produtos por categoria.
- Adicionar produtos ao carrinho.
- Aumentar e diminuir quantidades.
- Remover produtos do carrinho.
- Visualizar subtotais.
- Visualizar o valor total do pedido.
- Confirmar o pedido.
- Visualizar uma confirmação contendo o resumo do pedido.

O sistema deverá ser simples, minimalista e intuitivo.

# 2. PÁGINAS

A aplicação deverá possuir uma única página principal, sem necessidade de login ou navegação complexa.

## 2.1. Página principal — Cardápio digital

### Cabeçalho

Apresentar:

- Nome fictício do estabelecimento: "Bella Itália".
- Identificação visual do cardápio.
- Ícone de carrinho de compras.
- Indicador da quantidade total de itens no carrinho.

O nome deverá ser utilizado apenas como identificação visual fictícia.

### Área de pesquisa e filtros

Implementar:

- Campo de pesquisa por nome do produto.
- Filtro por categoria.
- Opção "Todos" para visualizar todos os produtos.

Categorias simuladas:
- Entradas.
- Massas.
- Pizzas.
- Bebidas.
- Sobremesas.

Os filtros deverão funcionar em conjunto.

### Listagem de produtos

Apresentar os produtos em cards individuais.

Cada card deverá conter:

- Imagem ilustrativa do produto.
- Nome.
- Descrição breve.
- Preço em reais (R$).
- Botão "Adicionar ao carrinho".

Utilizar produtos fictícios para demonstrar o funcionamento.

Exemplos:

- Bruschetta italiana.
- Lasanha à bolonhesa.
- Espaguete carbonara.
- Pizza margherita.
- Refrigerante.
- Tiramisù.

Os produtos deverão apresentar imagens ilustrativas coerentes com seus nomes.

### Área do carrinho

Criar uma área para visualizar os produtos selecionados.

Cada item deverá apresentar:

- Nome do produto.
- Preço unitário.
- Quantidade selecionada.
- Subtotal do item.
- Botão para aumentar quantidade.
- Botão para diminuir quantidade.
- Botão para remover o item.

Apresentar também:

- Quantidade total de itens.
- Valor total do pedido.
- Botão "Confirmar pedido".

O carrinho poderá ser apresentado em um painel lateral no desktop e em um painel adaptado para dispositivos móveis.

### Confirmação do pedido

Após confirmar o pedido, apresentar uma mensagem de sucesso contendo:

- Título: "Pedido confirmado!"
- Mensagem: "Seu pedido foi registrado com sucesso."
- Lista dos produtos selecionados.
- Quantidade de cada produto.
- Preço unitário.
- Subtotal de cada item.
- Valor total do pedido.

Apresentar um botão "Voltar ao cardápio".

A confirmação deverá ser apenas simulada, sem envio para servidores ou serviços externos.

# 3. COMPORTAMENTOS

## 3.1. Visualização dos produtos

Ao acessar a aplicação, o usuário deverá visualizar os produtos disponíveis.

Os produtos deverão ser apresentados de forma organizada, com imagens, nomes, descrições e preços.

## 3.2. Pesquisa e filtros

O usuário deverá conseguir:

- Pesquisar produtos pelo nome.
- Filtrar produtos por categoria.
- Visualizar todos os produtos novamente.

A pesquisa deverá ser realizada sem recarregar a página.

Os filtros deverão funcionar simultaneamente.

Quando nenhum produto corresponder à pesquisa, apresentar:

"Nenhum produto encontrado."

## 3.3. Adicionar ao carrinho

1. O usuário seleciona um produto.
2. Clica em "Adicionar ao carrinho".
3. O produto é adicionado ao carrinho.
4. O indicador de quantidade do carrinho é atualizado.
5. O sistema recalcula automaticamente os valores.

Se o produto já estiver no carrinho, aumentar sua quantidade em uma unidade, evitando duplicações desnecessárias de linhas para o mesmo produto.

## 3.4. Alterar quantidade

O usuário deverá conseguir aumentar ou diminuir a quantidade dos produtos.

Regras:

- O botão "+" aumenta a quantidade em uma unidade.
- O botão "-" diminui a quantidade em uma unidade.
- A quantidade mínima deverá ser 1.
- Ao tentar diminuir a quantidade abaixo de 1, remover o produto do carrinho somente mediante ação explícita de remoção.
- O subtotal deverá ser recalculado automaticamente.

## 3.5. Remover produtos

O usuário deverá conseguir remover individualmente qualquer produto do carrinho.

Após a remoção:

- Atualizar a quantidade de itens.
- Recalcular o valor total.
- Atualizar a interface imediatamente.

## 3.6. Cálculo dos valores

Implementar os seguintes cálculos:

Subtotal do produto:

Preço unitário × Quantidade.

Total do pedido:

Soma dos subtotais de todos os produtos selecionados.

Exemplo:

Produto A:
- Preço unitário: R$ 30,00.
- Quantidade: 2.
- Subtotal: R$ 60,00.

Produto B:
- Preço unitário: R$ 20,00.
- Quantidade: 1.
- Subtotal: R$ 20,00.

Total do pedido: R$ 80,00.

Os cálculos deverão utilizar precisão adequada para valores monetários, evitando erros de arredondamento.

Exibir os valores sempre no formato brasileiro de moeda: R$ 0,00.

## 3.7. Confirmar pedido

1. O usuário adiciona os produtos ao carrinho.
2. Confere as quantidades e valores.
3. Clica em "Confirmar pedido".
4. O sistema verifica se o carrinho possui produtos.
5. Se estiver vazio, impede a confirmação e apresenta uma mensagem compreensível.
6. Se possuir produtos, apresenta a confirmação do pedido.
7. Exibe o resumo completo dos itens e o valor total.

Após a confirmação, o pedido deverá ser tratado como finalizado na demonstração.

Não implementar pagamento, envio, impressão ou integração com sistemas externos.

# 4. COMPONENTES REUTILIZÁVEIS

Organizar o projeto utilizando componentes independentes:

- Header: cabeçalho da aplicação.
- ProductSearch: campo de pesquisa.
- CategoryFilter: filtros de categorias.
- ProductList: listagem dos produtos.
- ProductCard: card individual de produto.
- ShoppingCart: painel do carrinho.
- CartItem: item individual do carrinho.
- CartSummary: resumo dos valores.
- OrderConfirmation: confirmação do pedido.
- EmptyState: estado vazio.
- LoadingOverlay: indicador de carregamento.
- ToastNotification: notificações de sucesso e erro.

Manter uma estrutura organizada e de fácil manutenção.

# 5. CONTROLE DE ESTADOS DA INTERFACE

Implementar os seguintes estados:

## 5.1. Estado vazio do carrinho

Quando não houver produtos selecionados:

Apresentar:

"Seu carrinho está vazio."

"Adicione produtos do cardápio para começar seu pedido."

O botão de confirmação deverá permanecer desabilitado ou impedir a ação com uma mensagem explicativa.

## 5.2. Estado sem resultados

Quando a pesquisa ou o filtro não encontrar produtos:

"Nenhum produto encontrado."

Apresentar orientação para alterar a pesquisa ou selecionar outra categoria.

## 5.3. Estado de carregamento

Durante as operações simuladas:

- Exibir indicador de carregamento.
- Aplicar overlay discreto.
- Desfocar levemente o fundo.
- Impedir interações duplicadas durante o processamento.
- Remover o indicador após a operação.

Não criar carregamentos artificiais excessivamente demorados.

## 5.4. Estado de erro

Apresentar notificações em vermelho no canto inferior direito.

Exemplos:

- "Não foi possível adicionar o produto."
- "Não foi possível atualizar o carrinho."
- "Não foi possível confirmar o pedido."
- "Adicione produtos antes de confirmar seu pedido."

As mensagens deverão ser claras e desaparecer automaticamente após alguns segundos.

## 5.5. Estado de sucesso

Apresentar notificações em verde-claro no canto inferior direito.

Exemplos:

- "Produto adicionado ao carrinho!"
- "Quantidade atualizada!"
- "Produto removido do carrinho!"
- "Pedido confirmado com sucesso!"

## 5.6. Estado de confirmação

Após confirmar o pedido, apresentar um resumo organizado contendo os produtos, quantidades, subtotais e valor total.

Não apresentar dados fictícios de pagamento ou entrega.

# 6. RESPONSIVIDADE

A aplicação deverá funcionar adequadamente em:

- Computadores desktop.
- Notebooks.
- Tablets.
- Smartphones.

Requisitos:

- Layout adaptável.
- Cards organizados em grade conforme o tamanho da tela.
- Desktop com múltiplas colunas.
- Smartphone com uma ou duas colunas, conforme a largura disponível.
- Carrinho adaptado para telas pequenas.
- Botões com áreas de interação confortáveis.
- Textos legíveis.
- Imagens proporcionais.
- Nenhum componente deverá ultrapassar os limites da tela.
- Evitar rolagem horizontal desnecessária.

Priorizar a experiência mobile.

# 7. ACESSIBILIDADE

Seguir boas práticas de acessibilidade:

- Utilizar HTML semântico.
- Associar labels aos campos.
- Garantir navegação por teclado.
- Utilizar indicadores visuais de foco.
- Garantir contraste adequado.
- Utilizar aria-label nos botões com apenas ícones.
- Garantir que os botões de quantidade sejam acessíveis.
- Apresentar mensagens compreensíveis.
- Não utilizar somente cores para transmitir informações.
- Utilizar textos alternativos nas imagens dos produtos.
- Garantir que o carrinho seja acessível por teclado e leitor de tela.

# 8. LIMITES E RESTRIÇÕES DO ESCOPO

ATENÇÃO: desenvolver exclusivamente o FRONT-END.

### Tecnologias

Utilizar:
- React.
- TypeScript.
- CSS ou Tailwind CSS.

Organizar os componentes e os estados de maneira adequada.

### Dados simulados

Criar uma lista de produtos fictícios diretamente no projeto.

Cada produto deverá possuir:

- ID.
- Nome.
- Descrição.
- Preço.
- Categoria.
- Imagem ilustrativa.

Todas as operações deverão funcionar localmente utilizando estados em memória.

Identificar claramente os dados como simulados.

Não implementar persistência em banco de dados ou armazenamento externo.

### Não implementar:

- Autenticação.
- Login.
- Cadastro de usuários.
- Banco de dados.
- Supabase.
- Firebase.
- Back-end.
- APIs externas.
- Integrações externas.
- Pagamentos.
- PIX.
- Cartão de crédito.
- Entrega ou cálculo de frete.
- Rastreamento de pedidos.
- Painel administrativo.
- Cadastro ou edição de produtos pelo cliente.
- Relatórios.
- Histórico de pedidos.
- Funcionalidades adicionais não especificadas.

Não criar funcionalidades fora do escopo.

# 9. CRITÉRIOS DE ACEITAÇÃO VISUAL

## Identidade visual

Utilizar as cores da bandeira da Itália como referência para a identidade visual.

Paleta sugerida:

- Verde: #008C45.
- Branco: #FFFFFF.
- Vermelho: #CD212A.
- Fundo neutro: #F7F7F5.
- Texto: #292929.

O verde deverá ser a principal cor de destaque.

O vermelho deverá ser utilizado de maneira moderada, principalmente em detalhes e elementos de destaque.

O branco deverá predominar no fundo da aplicação.

Evitar utilizar grandes áreas de verde e vermelho simultaneamente para não deixar a interface carregada.

## Estilo visual

- Design minimalista.
- Interface moderna e profissional.
- Cards com cantos arredondados.
- Sombras discretas.
- Imagens de boa qualidade.
- Tipografia legível.
- Espaçamento consistente.
- Botões intuitivos.
- Hierarquia visual clara.

O cardápio deverá transmitir uma identidade visual italiana, sem exagerar em elementos decorativos.

## Organização visual

Priorizar a seguinte hierarquia:

1. Cabeçalho com identificação do estabelecimento.
2. Campo de pesquisa.
3. Filtros de categorias.
4. Lista de produtos.
5. Carrinho de compras.
6. Resumo e confirmação do pedido.

# 10. LISTA DE REQUISITOS E TESTES

Implementar e validar os seguintes cenários:

| ID | Requisito | Teste esperado |
|---|---|---|
| RF01 | Visualizar produtos | Todos os produtos simulados aparecem corretamente. |
| RF02 | Pesquisar produtos | Pesquisar pelo nome retorna os produtos correspondentes. |
| RF03 | Filtrar categorias | Selecionar uma categoria apresenta somente seus produtos. |
| RF04 | Adicionar produto | Produto aparece no carrinho após clicar em adicionar. |
| RF05 | Adicionar produto repetido | A quantidade do item existente aumenta. |
| RF06 | Aumentar quantidade | O subtotal e o total são atualizados. |
| RF07 | Diminuir quantidade | O subtotal e o total são atualizados. |
| RF08 | Remover produto | O item desaparece do carrinho. |
| RF09 | Calcular subtotal | Preço multiplicado pela quantidade. |
| RF10 | Calcular total | Soma correta de todos os subtotais. |
| RF11 | Impedir pedido vazio | Não permite confirmar um carrinho sem produtos. |
| RF12 | Confirmar pedido | Exibe a mensagem e o resumo dos itens. |
| RF13 | Responsividade | Interface funciona em desktop e dispositivos móveis. |
| RF14 | Acessibilidade | Campos e botões podem ser utilizados por teclado. |
| RF15 | Estado vazio | Exibe mensagem quando o carrinho não possui produtos. |
| RF16 | Estado de erro | Apresenta mensagem compreensível quando ocorre uma validação inválida. |
| RF17 | Estado de sucesso | Apresenta notificações após operações bem-sucedidas. |

# INSTRUÇÃO FINAL

Antes de iniciar o desenvolvimento, interprete todos os requisitos.

Desenvolva exclusivamente o front-end, utilizando dados simulados e estados locais.

Implemente todas as funcionalidades descritas e valide os cenários de teste.

Não adicione recursos extras.

Não implemente banco de dados, autenticação, pagamentos ou integrações externas.

O resultado deverá ser um MVP funcional, minimalista, responsivo e intuitivo, seguindo a identidade visual inspirada na bandeira da Itália.

Priorize a experiência do cliente, a facilidade de uso e a precisão dos cálculos do carrinho.