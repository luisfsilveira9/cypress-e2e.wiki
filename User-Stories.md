# 📖 User Stories para Automação no SauceDemo  

Aqui estão as **User Stories** detalhadas para o desafio de automação no **SauceDemo**, agora com links diretos para TODOS os **Casos de Teste** correspondentes.  

---

## 🛠️ User Story 1: Login no Sistema  
**Como** um usuário do SauceDemo,  
**Quero** acessar minha conta com credenciais válidas,  
**Para** visualizar os produtos disponíveis.  

### ✅ Critérios de Aceitação:  
- O usuário deve conseguir fazer login com credenciais válidas.  
- Se o login for bem-sucedido, o usuário deve ser redirecionado para a página de produtos.  
- Se o login falhar (credenciais inválidas), uma mensagem de erro apropriada deve ser exibida.  

🔗 **Casos de Teste:**  
- [CT01 - Login bem-sucedido](./Test-Cases#-ct01---login-bem-sucedido)  
- [CT02 - Login com senha incorreta](./Test-Cases#-ct02---login-com-senha-incorreta)  
- [CT03 - Login com usuário inexistente](./Test-Cases#-ct03---login-com-usuário-inexistente)  
- [CT04 - Login sem preencher os campos](./Test-Cases#-ct04---login-sem-preencher-os-campos)  

---

## 🛒 User Story 2: Adicionar Produto ao Carrinho  
**Como** um usuário autenticado,  
**Quero** adicionar produtos ao carrinho,  
**Para** poder visualizar e comprar os itens escolhidos.  

### ✅ Critérios de Aceitação:  
- O usuário deve conseguir adicionar um ou mais produtos ao carrinho.  
- O ícone do carrinho deve exibir a quantidade correta de itens.  
- O usuário deve conseguir visualizar os produtos adicionados na página do carrinho.  

🔗 **Casos de Teste:**  
- [CT05 - Adicionar um produto ao carrinho](./Test-Cases#-ct05---adicionar-um-produto-ao-carrinho)  
- [CT06 - Adicionar múltiplos produtos ao carrinho](./Test-Cases#-ct06---adicionar-múltiplos-produtos-ao-carrinho)  
- [CT07 - Validar se o contador do carrinho é atualizado corretamente](./Test-Cases#-ct07---validar-se-o-contador-do-carrinho-é-atualizado-corretamente)  

---

## 🗑️ User Story 3: Remover Produto do Carrinho  
**Como** um usuário autenticado,  
**Quero** remover produtos do carrinho,  
**Para** garantir que apenas os itens desejados sejam comprados.  

### ✅ Critérios de Aceitação:  
- O usuário deve conseguir remover um produto do carrinho.  
- O ícone do carrinho deve atualizar corretamente a quantidade de itens.  
- Se o carrinho estiver vazio, deve ser exibida uma mensagem apropriada.  

🔗 **Casos de Teste:**  
- [CT08 - Remover um produto do carrinho](./Test-Cases#-ct08---remover-um-produto-do-carrinho)  
- [CT09 - Tentar remover um item de um carrinho vazio](./Test-Cases#-ct09---tentar-remover-um-item-de-um-carrinho-vazio)  

---

## 💳 User Story 4: Finalizar Compra com Sucesso  
**Como** um usuário autenticado,  
**Quero** finalizar a compra após adicionar itens ao carrinho,  
**Para** concluir minha compra com sucesso.  

### ✅ Critérios de Aceitação:  
- O usuário deve acessar o carrinho e clicar em **Checkout**.  
- O usuário deve preencher os dados necessários (Nome, Sobrenome e CEP).  
- Ao clicar em **Finalizar**, uma mensagem de sucesso deve ser exibida.  
- O carrinho deve ser esvaziado após a finalização da compra.  

🔗 **Casos de Teste:**  
- [CT10 - Finalizar compra com sucesso](./Test-Cases#-ct10---finalizar-compra-com-sucesso)  

---

## ⚠️ User Story 5: Validação de Erros no Checkout  
**Como** um usuário autenticado,  
**Quero** receber mensagens de erro caso eu não preencha os campos obrigatórios,  
**Para** saber quais informações são necessárias para finalizar minha compra.  

### ✅ Critérios de Aceitação:  
- Se o usuário tentar prosseguir sem preencher os dados obrigatórios, uma mensagem de erro deve ser exibida.  
- A compra só deve ser permitida se todos os campos estiverem corretamente preenchidos.  

🔗 **Casos de Teste:**  
- [CT11 - Tentativa de checkout sem preencher os campos obrigatórios](./Test-Cases#-ct11---tentativa-de-checkout-sem-preencher-os-campos-obrigatórios)  
- [CT12 - Inserir CEP inválido no checkout](./Test-Cases#-ct12---inserir-cep-inválido-no-checkout)  
- [CT13 - Tentar finalizar compra sem itens no carrinho](./Test-Cases#-ct13---tentar-finalizar-compra-sem-itens-no-carrinho)  

---

📌 **[Voltar para o início](./Home)**  
