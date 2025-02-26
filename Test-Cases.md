# 🧪 Test Cases - Automação SauceDemo  

Aqui estão os **Casos de Teste** detalhados para a automação no **SauceDemo**. Cada caso de teste está vinculado à sua **User Story** correspondente.  

---

## 🛠️ 1. Login no Sistema  

### 🔹 **CT01 - Login bem-sucedido**  
**📌 User Story:** [Login no Sistema](./User-Stories#user-story-1-login-no-sistema)  
**Objetivo:** Validar que um usuário com credenciais válidas consegue acessar o sistema corretamente.  
**Passos:**  
1. Acessar a página de login.  
2. Inserir usuário e senha válidos.  
3. Clicar no botão "Login".  
4. Validar que o usuário é redirecionado para a página de produtos.  
**Resultado Esperado:** O usuário consegue acessar o sistema.  

### 🔹 **CT02 - Login com senha incorreta**  
**📌 User Story:** [Login no Sistema](./User-Stories#user-story-1-login-no-sistema)  
**Objetivo:** Validar que o sistema exibe uma mensagem de erro ao inserir uma senha incorreta.  
**Passos:**  
1. Acessar a página de login.  
2. Inserir um usuário válido e uma senha incorreta.  
3. Clicar no botão "Login".  
4. Validar que uma mensagem de erro é exibida.  
**Resultado Esperado:** Mensagem de erro indicando credenciais inválidas.  

### 🔹 **CT03 - Login com usuário inexistente**  
**📌 User Story:** [Login no Sistema](./User-Stories#user-story-1-login-no-sistema)  
**Objetivo:** Testar se o sistema bloqueia logins com usuários que não existem.  
**Passos:**  
1. Acessar a página de login.  
2. Inserir um usuário não cadastrado.  
3. Clicar no botão "Login".  
**Resultado Esperado:** O sistema exibe uma mensagem de erro.  

### 🔹 **CT04 - Login sem preencher os campos**  
**📌 User Story:** [Login no Sistema](./User-Stories#user-story-1-login-no-sistema)  
**Objetivo:** Validar que o sistema não permite login sem inserir credenciais.  
**Passos:**  
1. Acessar a página de login.  
2. Deixar os campos vazios.  
3. Clicar no botão "Login".  
**Resultado Esperado:** O sistema exibe uma mensagem de erro obrigando o preenchimento dos campos.  

---

## 🛒 2. Adicionar Produto ao Carrinho  

### 🔹 **CT05 - Adicionar um produto ao carrinho**  
**📌 User Story:** [Adicionar Produto ao Carrinho](./User-Stories#user-story-2-adicionar-produto-ao-carrinho)  
**Objetivo:** Garantir que um usuário pode adicionar um único produto ao carrinho.  
**Passos:**  
1. Logar no sistema.  
2. Clicar no botão "Adicionar ao carrinho" de um produto.  
3. Validar que o ícone do carrinho mostra o número correto de itens.  
**Resultado Esperado:** O produto é adicionado ao carrinho.  

### 🔹 **CT06 - Adicionar múltiplos produtos ao carrinho**  
**📌 User Story:** [Adicionar Produto ao Carrinho](./User-Stories#user-story-2-adicionar-produto-ao-carrinho)  
**Objetivo:** Validar que o usuário pode adicionar vários produtos ao carrinho.  
**Passos:**  
1. Logar no sistema.  
2. Adicionar três produtos diferentes ao carrinho.  
3. Verificar que o número no ícone do carrinho está correto.  
**Resultado Esperado:** Todos os produtos são adicionados corretamente.  

### 🔹 **CT07 - Validar se o contador do carrinho é atualizado corretamente**  
**📌 User Story:** [Adicionar Produto ao Carrinho](./User-Stories#user-story-2-adicionar-produto-ao-carrinho)  
**Objetivo:** Garantir que o número no ícone do carrinho é atualizado corretamente após adicionar produtos.  
**Passos:**  
1. Logar no sistema.  
2. Adicionar e remover produtos do carrinho.  
**Resultado Esperado:** O contador reflete corretamente a quantidade de itens no carrinho.  

---

## 🗑️ 3. Remover Produto do Carrinho  

### 🔹 **CT08 - Remover um produto do carrinho**  
**📌 User Story:** [Remover Produto do Carrinho](./User-Stories#user-story-3-remover-produto-do-carrinho)  
**Objetivo:** Garantir que um usuário pode remover um produto do carrinho.  
**Passos:**  
1. Logar no sistema e adicionar um produto ao carrinho.  
2. Acessar o carrinho e remover o produto.  
3. Verificar que o produto foi removido.  
**Resultado Esperado:** O carrinho não contém mais o produto removido.  

### 🔹 **CT09 - Tentar remover um item de um carrinho vazio**  
**📌 User Story:** [Remover Produto do Carrinho](./User-Stories#user-story-3-remover-produto-do-carrinho)  
**Objetivo:** Validar que o sistema não permite remover produtos se o carrinho estiver vazio.  
**Passos:**  
1. Acessar o carrinho sem adicionar produtos.  
2. Tentar remover um item.  
**Resultado Esperado:** O sistema exibe uma mensagem indicando que o carrinho já está vazio.  

---

## 💳 4. Finalizar Compra  

### 🔹 **CT10 - Finalizar compra com sucesso**  
**📌 User Story:** [Finalizar Compra com Sucesso](./User-Stories#user-story-4-finalizar-compra-com-sucesso)  
**Objetivo:** Garantir que um usuário pode finalizar uma compra corretamente.  
**Passos:**  
1. Logar no sistema e adicionar produtos ao carrinho.  
2. Ir para o checkout e preencher os dados necessários.  
3. Clicar em "Finalizar compra".  
**Resultado Esperado:** A compra é concluída com sucesso.  

---

## ⚠️ 5. Validação de Erros no Checkout  

### 🔹 **CT11 - Tentativa de checkout sem preencher os campos obrigatórios**  
**📌 User Story:** [Validação de Erros no Checkout](./User-Stories#user-story-5-validacao-de-erros-no-checkout)  
**Objetivo:** Validar que o sistema impede o checkout se os campos obrigatórios estiverem vazios.  
**Passos:**  
1. Adicionar produtos ao carrinho.  
2. Iniciar o checkout sem preencher os dados obrigatórios.  
3. Tentar finalizar a compra.  
**Resultado Esperado:** O sistema exibe mensagens de erro.  

### 🔹 **CT12 - Inserir CEP inválido no checkout**  
**📌 User Story:** [Validação de Erros no Checkout](./User-Stories#user-story-5-validacao-de-erros-no-checkout)  
**Objetivo:** Testar se o sistema bloqueia CEPs inválidos.  
**Passos:**  
1. Adicionar produtos ao carrinho.  
2. Iniciar o checkout e inserir um CEP inválido.  
3. Tentar finalizar a compra.  
**Resultado Esperado:** O sistema exibe uma mensagem de erro.  

### 🔹 **CT13 - Tentar finalizar compra sem itens no carrinho**  
**📌 User Story:** [Validação de Erros no Checkout](./User-Stories#user-story-5-validacao-de-erros-no-checkout)  
**Objetivo:** Validar que não é possível finalizar a compra sem itens no carrinho.  
**Passos:**  
1. Ir para o checkout sem adicionar produtos.  
**Resultado Esperado:** O sistema exibe uma mensagem de erro.  

---

📌 **[Voltar para o início](./Home)**  
