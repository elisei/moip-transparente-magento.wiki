#Uso de pré-cadastro 

[Siga em Video](https://www.youtube.com/watch?v=RE0IIgJtF6o)

Aqui você vai conseguir definir o comportamento do checkout em seu site, vejas as opções disponíveis:
![Moip Checkout Configuração de Layout](http://imagem.o2ti.com/gitimage/Moip_Checkout_Configuracao_de_layout.png)

##Usar Pré-Cadastro

> Obs: Em nossos testes de conversão quando ligado o item pré-cadastro e identificação houve uma significativa melhorar na conversão nos clientes pesquisados.

A opção aplica-se somente a clientes deslogados:

###Com Pré-cadastro
![Pré Cadastro Ativo](http://imagem.o2ti.com/gitimage/Pre_identificacao.png)

Após identificar-se:
![Pré Cadastro Não cadastrado](http://imagem.o2ti.com/gitimage/Formulario_Clean.png)

###Sem Pré-cadastro
![Pré Cadastro Desativado](http://imagem.o2ti.com/gitimage/Sem-Pre-cadastro.png)

##Opções de Layout

1. Em 3 Colunas - revisão do pedido fechada
![Em 3 Colunas](http://imagem.o2ti.com/gitimage/Layout_1.png)

2. Em 3 Colunas - revisão do pedido na lateral
![Em 3 Colunas](http://imagem.o2ti.com/gitimage/Layout_2.png)

3. Em 3 Colunas - revisão do pedido aberta embaixo
![Em 3 Colunas](http://imagem.o2ti.com/gitimage/Layout_3.png)

4. Em 2 Colunas
![Em 2 Colunas](http://imagem.o2ti.com/gitimage/Layout_4.png)


##Controle as cores e os textos

Você pode ainda controlar as cores aplicadas no checkout além dos textos presentes no pagamento.

#Importante
Todo o nosso código é aberto e 100% customizável, 

#Informações úteis:
Para editar css e layouts fique atento as nossos css e pastas de layout

Para o checkout
Os arquivos ficam em:

> app/design/frontend/**base/default**/template/MOIP/onestepcheckout

Para o pré-cadastro os aquivos ficam em:

> app/design/frontend/**base/default**/template/MOIP/onestepcheckout/cadastro

O arquvo da página é o: CreateAccount.phtml

Já para a finalização do checkout o arquivo é:

**daskboard.phtml**

Para Edição do Head e do próprio layout da página a edição deverá ser em:

> app/design/frontend/**base/default**/template/MOIP/onestepcheckout/page

Para o Moip:

> app/design/frontend/**base/default**/template/MOIP/transparente

Aqui recomendamos atenção aos arquivos, redirect.phtml e a própria pasta redirect, além disso há o arquivo SuccessDetails.phtml

Para qualquer edição de css a pasta veja os itens:

> skin/frontend/**base/default**/MOIP

para o checkout o aquivo onestepcheckout.css:

> skin/frontend/**base/default**/MOIP/onestepcheckout/css

para o moip o aquivo redirect.css para a página de sucesso:

> skin/frontend/**base/default**/MOIP/transparente/css

e form.css para o formulário da página de checkout.