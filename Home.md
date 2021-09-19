# Welcome to the Vendas wiki!    
Aqui darei uma breve introdução ao aplicativo, mostrando algumas das suas funcionalidades. Se há o interesse em checar pessoalmente, o download do APK atual está disponível em "Releases".  

O ideia do aplicativo é controlar as dívidas pendentes dos clientes sobre os produtos comprados, como se fosse um controle de gastos inverso, pois o valor que cada cliente deve é o que temos para receber.
Essa versão foi desenvolvida especificamente para controlar as vendas de cosméticos da minha mãe, mas pode ser facilmente convertido em um aplicativo de controle de gastos genérico  
Cada cliente possuirá um perfil, no qual é contido uma lista que mostra os produtos comprados, contendo a informação do valor e quantidade. No perfil, também é possível gerenciar as parcelas de pagamento, que quando pagas, modificam a dívida pendente. A soma da dívida de todos os clientes é mostrada na pagina inicial, e é o total que temos para receber 
## Página Inicial  
![home](https://user-images.githubusercontent.com/74129474/133942383-bf4ffb44-f334-4acf-8273-1654b859f1a5.png)  
A dívida em vermelho é a dívida total de todos os clientes, e o saldo é o que já foi pago desde o último reset.  
![2](https://user-images.githubusercontent.com/74129474/133942520-72d501a6-26bb-4457-9125-523e7357e23b.png)  
## Adicionando o cliente  
![3](https://user-images.githubusercontent.com/74129474/133942640-83d58984-8954-4506-8d09-1e51363083ef.png)  
O nome é a única informação que precisamos fornecer para adicionar um cliente  
![4](https://user-images.githubusercontent.com/74129474/133942670-e968443d-0a3b-4fcc-9796-e4965b86aed7.png)  
### Adicionando uma compra  
Ao pressionar sobre o cliente, abrirá um Dialog, onde será registrado suas compras e sua dívida.   
Para adicionar uma compra, precisamos fornecer o nome do produto, o preço, a marca, e a quantidade. A marca será usada como categoria para organizar as listas de produtos  
![5](https://user-images.githubusercontent.com/74129474/133942945-99ac198d-dfcd-47f0-86cc-c7a8076c5592.png)
![6](https://user-images.githubusercontent.com/74129474/133942868-7352fd00-e217-4285-bbcd-3afef85166c8.png)
![7](https://user-images.githubusercontent.com/74129474/133942894-1dc218bb-957f-4f42-a2d6-e6d88c0dcd42.png)
![8](https://user-images.githubusercontent.com/74129474/133943087-4b1c1d36-d303-4ba9-98ed-6c87784a8d91.png)  
Agora que o cliente comprou alguma coisa e teve sua dívida registrada, em algum momento ele pode realizar um pagamento de qualquer valor.  
![9](https://user-images.githubusercontent.com/74129474/133943131-48c0814e-2b14-48d7-8e1d-a6d6a5d67e84.png)
![10](https://user-images.githubusercontent.com/74129474/133943103-c3bbacf4-ad32-4645-956b-4a1a2708a943.png)  
Nesse caso, devia 30, pagou 7 e ainda ficou devendo 23, nosso saldo vindo desse cliente se torna 7.  
Podemos adicionar mais clientes para ver como fica  
![12](https://user-images.githubusercontent.com/74129474/133943432-327c90ab-8ae8-4984-9283-b3ea23920412.png)
![11](https://user-images.githubusercontent.com/74129474/133943257-729df01f-51ef-469d-91c5-466c85d0e19b.png)  
## PRÓXIMAS ATUALIZAÇÕES:  
Em breve será implementado a possibilidade de os clientes parcelarem as dívidas, o que permitirá prever o total que será recebido para cada mês
 seguinte