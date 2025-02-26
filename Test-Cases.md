# 🧪 Casos de Teste - Cypress SauceDemo  

Aqui estão os **Casos de Teste** organizados por funcionalidade, cobrindo cenários **positivos, negativos e exploratórios**.

Cada caso de teste está vinculado à sua respectiva **User Story**.

---

## 🔹 1. Login  

### ✅ CT01 - Login bem-sucedido  
🔗 **User Story:** [Login no Sistema](./User-Stories#user-story-1-login-no-sistema)  

**Pré-condição:**  
- O usuário deve ter credenciais válidas.  

**Passos:**  
1. Acessar a página de login.  
2. Inserir um usuário e senha válidos.  
3. Clicar no botão "Login".  

**Resultado Esperado:**  
- O usuário é redirecionado para a página de produtos.  

---

### ❌ CT02 - Login com senha incorreta  
🔗 **User Story:** [Login no Sistema](./User-Stories#user-story-1-login-no-sistema)  

**Pré-condição:**  
- O usuário deve ter uma conta válida.  

**Passos:**  
1. Acessar a página de login.  
2. Inserir um usuário válido e uma senha incorreta.  
3. Clicar no botão "Login".  

**Resultado Esperado:**  
- O login deve falhar e uma mensagem de erro deve ser exibida.  

---

## 🔹 2. Carrinho de Compras  

### ✅ CT03 - Adicionar um produto ao carrinho  
🔗 **User Story:** [Adicionar Produto ao Carrinho](./User-Stories#user-story-2-adicionar-produto-ao-carrinho)  

**Pré-condição:**  
- O usuário deve estar autenticado.  

**Passos:**  
1. Acessar a página de produtos.  
2. Selecionar um item e clicar no botão "Adicionar ao Carrinho".  
3. Ir para o carrinho.  

**Resultado Esperado:**  
- O item deve aparecer no carrinho.  

---

### ❌ CT04 - Tentar remover um item de um carrinho vazio  
🔗 **User Story:** [Remover Produto do Carrinho](./User-Stories#user-story-3-remover-produto-do-carrinho)  

**Pré-condição:**  
- O usuário deve estar autenticado e com o carrinho vazio.  

**Passos:**  
1. Acessar a página do carrinho.  
2. Tentar clicar no botão "Remover".  

**Resultado Esperado:**  
- Nenhuma ação deve ocorrer e uma mensagem apropriada deve ser exibida.  

---

## 🔹 3. Finalização da Compra  

### ✅ CT05 - Finalizar compra com sucesso  
🔗 **User Story:** [Finalizar Compra com Sucesso](./User-Stories#user-story-4-finalizar-compra-com-sucesso)  

**Pré-condição:**  
- O usuário deve ter itens no carrinho.  

**Passos:**  
1. Acessar o carrinho.  
2. Clicar no botão "Checkout".  
3. Preencher os campos obrigatórios (Nome, Sobrenome, CEP).  
4. Clicar em "Final
