# Importante

O teste de compatibilidade de sua loja com novo padrão de tls está disponível somente para transações em sandbox (ambiente de teste Moip), por isto você deverá primeiro configurar esse ambiente antes de realizar qualquer alterações no código.

É altamente recomendável que após configurar o ambiente de testes (ver configurações iniciais do módulo) que realize compras de testes, caso ocorra tudo bem você deverá prosseguir com a alteração.

## Alterar endpoint do ambiente de teste

O Moip criou um novo ambiente de teste específico onde validará o protocolo utilizado, para ter acesso a esse novo ambiente você deverá personalizar o arquivo [Api.php](https://github.com/elisei/moip-transparente-magento/blob/master/app/code/local/MOIP/Transparente/Model/Api.php#L6) na linha destacada (6 linhas) alterando de:

   ` const ENDPOINT_TEST = "https://sandbox.moip.com.br/v2/";`

para:

  `  const ENDPOINT_TEST = "https://sandbox-tls.moip.com.br/v2/";`

Após isto é só salvar o arquivo e poderá realizar novos testes de pagamento.

Em caso de erros para processar os pedidos após essa alteração você deverá entrar em contato com seu host solicitando a alteração do protocolo de tls para a versão 1.2.

Saiba mais em: https://dev.moip.com.br/page/atualiza%C3%A7%C3%A3o-do-protocolo-de-seguran%C3%A7a-tls-12#section-o-que-devo-fazer


### Atenção

O módulo não realiza o set da versão de tls usada nos curl's de comunicação com o Moip, sendo assim não é necessário qualquer ação no módulo, essa orientação é apenas para testar a compatibilidade (ou não) com novo padrão requerido.
