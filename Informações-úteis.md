# Informações úteis
Aqui teremos um copilado de informações úteis ao uso do módulo.

## Configura Google Analytics e demais tags de acompanhamento.

Nossa módulo irá consumir a página de sucesso nativa do seu Magento, sendo assim qualquer regra que desejar implementar para essa finalidade poderá ser feita diretamente em seu arquivo success.phtml do seu tema. 

Caso queira ainda rastrear demais informações é útil saber as urls de finalização criadas no processo de checkout, são elas:

### Sessão para clientes não cadastrados ou logados
1. Identificação

É a sessão de identificação do cliente, onde ele irá digitar o email ela ficará em:
seusite.com.br/checkout/onepage/cadastro/

2. Pagamento

É a sessão onde o cliente escolherá o meio de envio e forma de pagamento ela fica em:
seusite.com.br/checkout/onepage

3. Página de sucesso

É a etapa onde será exibido informações do pedido realizado:
seusite.com.br/checkout/onepage/success

### Sessão para cliente já logados
Os processos de pagamento passam apenas pela etapa 2 e 3! 

