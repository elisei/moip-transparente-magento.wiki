# Configurando Meio de Pagamento

[Siga em Video](https://www.youtube.com/watch?v=ynFuuIt6dKs)


## 1. Vá até a sessão Sistema > Configurações > Formas de Pagamento:
![Sistema > Configurações > Formas de Pagamento](http://imagem.o2ti.com/gitimage/Sistema_Configuracoes_Formas_de_Pagamento.png)

### 1.1 Crie uma validação para as comunicações que o moip vai fazer com o seu site e salve
Essa validação pode ser qualquer termo que desejar, exemplo: retornomoipmeusite123
![Insira a Validação de comunicação](http://imagem.o2ti.com/gitimage/Formas_de_Pagamento-1.png)

## 2. Autorizar Módulo
![Autorizar Módulo Moip ](http://imagem.o2ti.com/gitimage/Formas_de_Pagamento-2.png)

### 2.1 Logar-se com sua conta Moip

### 2.1 Clicar em Autorizar
Após clicar em autorizar você será encaminhado ao seu site, se seu cache estiver desativado você já poderá testar.

## 3.Limpe o Cache do Magento
[Ver Passo 1](https://github.com/elisei/moip-transparente-magento/wiki/1---Como-Instalar#1-em-seu-admin-do-seu-magento-desative-o-cache)

## 4. Conflito de Js
De acordo com o tema que usa demais módulos você poderá ter alguns conflitos de js, nesse caso você deverá realizar a remoção dos js conflitantes dentro das nossas sessões, para isto liste quais são os js conflitantes e realize a remoção deles conforme exemplificamos em:
https://github.com/elisei/moip-transparente-magento/blob/master/app/design/frontend/base/default/layout/moip_onestepcheckout.xml#L31-L36
Note que alinha faz referencia apenas a sessão checkout_onepage_cadastro que é a página de cadastro, além dela haverá a checkout_onepage_editaddress e checkout_onepage_index e você deverá implementar nelas também.
Se utilizar outros módulos de pagamento veja se há loading de outras bibliotecas de js diretamente no código, por exemplo: https://github.com/pagseguro/magento/blob/master/app/design/frontend/base/default/template/uol/pagseguro/loading.phtml#L32 onde há o load direto na phtml, você deverá comentar o remover a linha.