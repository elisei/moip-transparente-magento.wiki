#1. Habilitar e configurar bibliotecas
![Habilitar e Configurar](http://imagem.o2ti.com/gitimage/Habilitar-Compra-1-Clique.png)

> Obs: Para os itens de jquery e bootstrap consulte o processo detalhado em:
[Uso de Jquery e Bootstrap](https://github.com/elisei/moip-transparente-magento/wiki/3-Configurar-Checkout-Moip-Carrinho#1uso-de-jquery-e-bootstrap)

#2. Implemente em seu Layout na Página de Produto:
Em seu ftp navegue até o arquivo view.phtml ele fica em:
 
`app/design/frontend/**rwd**/**default**/template/catalog/product`

Sendo que os itens: **rwd**/**default**/ variam de acordo com o tema que você utiliza, exemplo:
Para o tema Ultimo o caminho ficaria:

`app/design/frontend/**ultimo**/**default**/template/catalog/product`

Já para o tema Porto ficaria:

`app/design/frontend/**venedor**/**default**/template/catalog/product`

> Consulte seu designer ou a empresa contratada para elaborar o seu tema para saber mais informações de onde editar a página de produto do seu site. 

E Após abrir o arquivo insira o código:

`<?php echo $this->getChildHtml('parcelas') ?>`

Salve e envie de volta o arquivo ao servidor.

#2. Implemente em seu Layout na Página de Categoria e Busca:

No mesmo caminho do passo 1 vocẽ deverá localizar também um arquivo chamado list.phtml você deverá baixa-lo para edição.

Nele você irá incluir logo no inicio do arquivo:

`<?php $moip = Mage::helper('transparente'); ?>`

E localizar o item **getPriceHtml** (ele deverá aparecer duas vezes) logo a baixo de cara ocorrência do item insira:

`<?php echo $moip->getParcelas($_product->getFinalPrice(), 'reduzido'); ?>

Salve e encaminhe o servidor!`