# Passo inicial para a Instalação:
Para uso do checkout é obrigatório remoção de outros OSC do magento.

[Siga em Video](https://www.youtube.com/watch?v=5e5j407VLGI)

## 1. Em seu admin do seu magento, desative o cache

### 1.1 Vá em Sistema > Gerenciar Cache ver print 
![Menu Desativar Cache](http://imagem.o2ti.com/gitimage/Menu_desativar_cache.png)

### 1.2 - Selecione os itens e clique em desativar ver print
![Desativar Cache](http://imagem.o2ti.com/gitimage/Desativar_Cache.png)

## 2. Desative a Copilação do magento caso esteja ativada:
    
### 2.1 - Vá em Sistema > Ferramentas > Copilação ver print:
![Menu Desativar Copilação](http://imagem.o2ti.com/gitimage/Menu_Desativar_Copilacao.png)
  
###2.2 - Clique em desativar copilação:ver print: 
![Desativar Copilação](http://imagem.o2ti.com/gitimage/Compilacao_Desativado.png)


# Pré Requisitos fundamentais do Módulo:

## 1 - Cadastro de cliente:

- É necessário usar 4 linhas de endereço
- É necessário habilitar como obrigatório o CPF
- É necessário habilitar como obrigatório a Data de Nascimento

### Para realizar esse processo vá em:

Sistema > Configurações > Na lateral idenfique a sessão Clientes e nela clique no item Configurações e altere os dados da Aba Opções de nome e endereço como informado abaixo:
![Menu Configurações de Clientes](http://imagem.o2ti.com/gitimage/Configurando_Clientes.png)


## 2 - Para uso do Moip Checkout:

Caso vá utilizar também o Moip Checkout (Carrinho Moip), há necessidade de realizar as seguites configurações. Geralmente em uma instalação padrão do Magento elas já devem estar prontas, mas convém conferir:

###2.1 País Padrão, selecione o Brasil:
Em Sistema > Configurações > Guia Geral > Aba Opções de Países
![País Padrão](http://imagem.o2ti.com/gitimage/Configuracao_Sistema_Pais_Padrao.png)

### 2.2 Habilitar Checkout Onepage e Perfil de Acesso ao Checkout:
Em Sistema > Configurações > Guia vendas item Fechar Pedido > Opções ao Fechar Pedido, habilite o Checkout Onepage e o acesso sem estar logado, ver print:
![Habilitar Checkout](http://imagem.o2ti.com/gitimage/Configuracao_Sistema_Fechar_Pedido.png)

### Atenção
O Magento não irá salvar o valor para um item não visível. Por isso pode ser necessário primeiro configurar o "Cliente Precisa Ser Registrado p/ Finalizar Pedido" como não, salvar e então alterar o "Permitir Checkout como Visitante" para sim e salvar novamente.

# Faça o Download do Arquivo clicando em:

https://github.com/elisei/moip-transparente-magento/archive/master.zip


#Tudo pronto é só descompactar o arquivo baixado e subir para o servidor na pasta root da loja.
Exemplo de pastas root do site:

`/public_html`
`/var/www/html/`
`/var/www/www.SEU_Site.com.br/`

A pasta root nada mais é que a pasta em que seu magento se encontra.

# Após isto deslogue e logue novamente no admin do Magento.

Isto é requerido para corrigir o erro 404 ao acessar o módulo admin.

Sua instalação está pronta, veja como configurar o módulo: