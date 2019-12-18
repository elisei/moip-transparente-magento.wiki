A preferência de webhooks é definida automaticamente quando "configura o retorno" no admin do módulo, não requer ação manual.

Caso tenha problemas com a notificação essas são as principais causas de erro no retorno de status:
Módulo desatualizado
1. Módulo desatualizado
2. SSL inválido, você pode verificar a validade de seu ssl aqui: https://www.sslshopper.com/ssl-checker.html
3. Domínio com acesso restrito. Acesso mediante senhas ou autenticações do tipo basic, configuração de dns locais...
4. Alterações no domínio após autorização do módulo (uso de https, virada de um domínio temporário para o domínio final)
5. Chave de acesso do Webhooks Inválida.
6. Duplicidades de envio
7. Bloqueio no firewall

Para o caso 1, atualize usando nosso repositório https://github.com/elisei/moip-transparente-magento. 

Para os casos 2 e 3, não há o que possamos fazer pelo módulo, requer ajuste do lado do servidor.

Para os casos 4 e 5, basta desconectar a autorização atual do módulo e refaze-la.

Para o item 6, em seu admin acesse Sistema > Configurações > Moip Avançado -> Informações da configuração atual e apague as entradas repetidas presentes. 

Para o item 7. geralmente ocorre quando utiliza um serviço de CDN onde o firewall bloqueia nosso acesso, nesse caso você deverá incluir nosso atual range de ip na lista de autorizados, segue nossos ips:
* 208.74.31.190
* 179.184.92.12
* 209.134.53.120
* 209.134.48.178
* 208.74.31.108
* 54.165.108.234