# Importante

[Siga em Video](https://www.youtube.com/watch?v=9TOlogeGysA)

Antes de iniciar a configuração do checkout certifique-se que realizou o processo descrito em:
[Guia de Uso do Checkout](https://github.com/elisei/moip-transparente-magento/wiki/1---Como-Instalar#2---para-uso-do-moip-checkout)

## Importante II

Para uso do checkout **é obrigatório remoção de outros OSC do magento**.



# 1.Uso de jQuery e Bootstrap

Vocẽ precisa identificar se seu site já utiliza o jQuery e o Bootstrap na composição do seu tema, descobrir isto é bem simples:

## 1.1 Caso esteja com a coplição de JS ligada desative:
Você vai verificar isto em Sistema > Configurações > Guia Avançado Item Desenvolvedor:
Na aba Configurações de javascript mude o item "Juntar Arquivos JavaScript" para não, caso esteja sim, e salve.
![Desativar Junção de Js](http://imagem.o2ti.com/gitimage/Guia-Avancado-Juncao-de-js.png)

## 1.2 Vá até o seu checkout em sua loja
Você irá fazer o processo como um consumidor normal, como se fosse realmente comprar um produto de sua loja.
Ao chegar no checkout irá clicar com o botão direto e clicar em seguida em "Ver código fonte da Página"
Procure por bootstrap e jquery nas primeiras linhas de seu código, algo semelhante a essa imagem:
![Exibir Código Fonte](http://imagem.o2ti.com/gitimage/Codigo_fonte.png)

## 2. Conflito de Js

De acordo com o tema que usa e demais módulos você poderá ter alguns conflitos de js, nesse caso você deverá realizar a remoção dos js conflitantes dentro das nossas sessões, para isto liste quais são os js conflitantes e realize a remoção deles conforme exemplificamos em:
https://github.com/elisei/moip-transparente-magento/blob/master/app/design/frontend/base/default/layout/moip_onestepcheckout.xml#L31-L36

Note que a linha faz referencia apenas a sessão checkout_onepage_cadastro que é a página de cadastro, além dela haverá a checkout_onepage_editaddress e checkout_onepage_index e você deverá implementar nelas também.

Se utilizar outros módulos de pagamento veja se há loading de outras bibliotecas de js diretamente no código, por exemplo: https://github.com/pagseguro/magento/blob/master/app/design/frontend/base/default/template/uol/pagseguro/loading.phtml#L32 onde há o load direto na phtml, você deverá comentar o remover a linha.

No exemplo há o uso pelo tema da biblioteca jquery, mas não há uso do bootstrap, sendo assim vamos marcar isto nas configurações:

Em Sistema > Configurações > Moip Avançado > Guia Geral
Colocaremos em "Habilitar jquery dos módulos?" como não e "Usar Bootstrap.js do módulo?" como sim:

![Configurações de bibliotecas](http://imagem.o2ti.com/gitimage/Uso_de_bibliotecas_js.png)

Salve e tente comprar, caso ainda persista o erro analise o console do navegador e remova demais js. 

Essa ação também pode ser feita para remover css, a lógica é a mesma só muda o <type> para css alocados na pasta skin ficará <type>skin_css</type> para alocados na pasta js (sim tem temas que fazem isso) <type>js_css</type>

## 2.1 de aplicação para o tema Porto

Pelo console do navegador irá ver alguns conflitos de js e erros de css, para corrigir basta acrescentar essas remoções:

https://gist.github.com/elisei/927891f72de61a87fbe58a0021c2efe8
nas tags `<reference name="head">`

Linhas de ocorrência em que deverá incluir
1. Página checkout/cadastro -> https://github.com/elisei/moip-transparente-magento/blob/master/app/design/frontend/base/default/layout/moip_onestepcheckout.xml#L9
2. Página checkout/editAddress -> https://github.com/elisei/moip-transparente-magento/blob/master/app/design/frontend/base/default/layout/moip_onestepcheckout.xml#L60
3. Página de checkout -> https://github.com/elisei/moip-transparente-magento/blob/master/app/design/frontend/base/default/layout/moip_onestepcheckout.xml#L123
`