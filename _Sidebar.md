1. Login
✅ Testes Positivos
🔹 CT01 - Login bem-sucedido
Dado que o usuário possui credenciais válidas
Quando ele inserir login e senha corretamente e clicar em "Login"
Então ele deve ser redirecionado para a página de produtos

🔹 CT02 - Login com diferentes tipos de usuários válidos

Usuário padrão
Usuário travado (locked_out_user)
Usuário com atraso no carregamento (performance_glitch_user)
❌ Testes Negativos
🔹 CT03 - Login com senha incorreta
🔹 CT04 - Login com usuário inexistente
🔹 CT05 - Login com campos vazios
🔹 CT06 - Login com SQL Injection (' OR 1=1 --)

🔍 Testes Exploratórios
🔹 CT07 - Testar limite de caracteres no campo usuário e senha
🔹 CT08 - Testar se a senha é visível ao digitar (deveria ser mascarada)