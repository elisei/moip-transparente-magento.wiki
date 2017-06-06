# Importante

[Siga em Video](https://www.youtube.com/watch?v=9TOlogeGysA)

Antes de iniciar a configuração do checkout certifique-se que realizou o processo descrito em:
[Guia de Uso do Checkout](https://github.com/elisei/moip-transparente-magento/wiki/1---Como-Instalar#2---para-uso-do-moip-checkout)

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

No exemplo há o uso pelo tema da biblioteca jquery, mas não há uso do bootstrap, sendo assim vamos marcar isto nas configurações:
Em Sistema > Configurações > Moip Avançado > Guia Geral
Colocaremos em "Habilitar jquery dos módulos?" como não e "Usar Bootstrap.js do módulo?" como sim:
![Configurações de bibliotecas](http://imagem.o2ti.com/gitimage/Uso_de_bibliotecas_js.png)
Salve e tente comprar!