#1. Habilitar e configurar bibliotecas

[Siga em Video](https://www.youtube.com/watch?v=bJ7-Br7QH7U)


![Habilitar e Configurar](http://imagem.o2ti.com/gitimage/Habilitar-Compra-1-Clique.png)

> Obs: Para os itens de jquery e bootstrap consulte o processo detalhado em:
[Uso de Jquery e Bootstrap](https://github.com/elisei/moip-transparente-magento/wiki/3-Configurar-Checkout-Moip-Carrinho#1uso-de-jquery-e-bootstrap)

#2. Implemente em seu Layout:

#2.1 Página de Produto 
Em seu ftp navegue até o arquivo view.phtml ele fica em:
 
`app/design/frontend/**rwd**/**default**/template/catalog/product`

Sendo que os itens: **rwd**/**default**/ variam de acordo com o tema que você utiliza, exemplo:
Para o tema Ultimo o caminho ficaria:

`app/design/frontend/**ultimo**/**default**/template/catalog/product`

Já para o tema Porto ficaria:

`app/design/frontend/**venedor**/**default**/template/catalog/product`

> Consulte seu designer ou a empresa contratada para elaborar o seu tema. 

E Após abrir o arquivo insira o código:

`<?php echo $this->getChildHtml('parcelas') ?>`

Salve e envie de volta o arquivo ao servidor. 

O Resultado ficará:

Sem mouse hover:
![Sem mouse hover](http://imagem.o2ti.com/gitimage/Pagina_de_produto-1.png)

Com mouse hover:
![Com mouse hover](http://imagem.o2ti.com/gitimage/Pagina_de_produto-2.png)

#2.1 Página de Categorias e demais widgets que trabalhem com o list.phtml 

Em seu ftp navegue até o arquivo list.phtml ele fica em:
 
`app/design/frontend/**rwd**/**default**/template/catalog/product`

Sendo que os itens: **rwd**/**default**/ variam de acordo com o tema que você utiliza, exemplo:
Para o tema Ultimo o caminho ficaria:

`app/design/frontend/**ultimo**/**default**/template/catalog/product`

Já para o tema Porto ficaria:

`app/design/frontend/**venedor**/**default**/template/catalog/product`

> Consulte seu designer ou a empresa contratada para elaborar o seu tema. 

E Após abrir o arquivo insira o código logo no começo do arquivo:

`<?php $moip = Mage::helper('transparente'); ?>`

Depois procure por price:

`<?php echo $this->getPriceHtml($_product, true) ?>`

e adicone logo abaixo:

`<?php echo $moip->getParcelas($_product->getFinalPrice(), 'reduzido'); ?>`

Atenção deverá aparecer duas vezes o item `<?php echo $this->getPriceHtml($_product, true) ?>` vocẽ deverá inserir 2 vezes o item acima.

Após isto, salve e envie de volta o arquivo ao servidor. 

Na página de categorias e demais widget:

![List.phtml](http://imagem.o2ti.com/gitimage/Pagina_de_categoria.png)
