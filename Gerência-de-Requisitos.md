# Gerência de Requisitos

## 1	Motivação e Propósito do Sistema 

A motivação do desenvolvimento e implementação do SysChicken surgiu da necessidade real de duas sócias de uma lanchonete que vende franguinho em Vitória. Não há qualquer tipo de sistema tecnológico para auxiliar nos pedidos, controle de estoque e de caixa e, por conta disso, o mínimo controle financeiro que existe acontece por meio de papeis. Muitas vezes os ingredientes acabam no meio da noite e ambas as sócias tiram dinheiro o do próprio bolso para suprir a necessidade momentânea de procurar algum estabelecimento aberto que tenha o produto. A fim de gerenciar a lanchonete, o SysChicken é um sistema com o propósito de oferecer o controle de pedidos, estoque e caixa, e com isso ajudar para que o estabelecimento se mantenha e cresça cada dia mais com o auxílio da Tecnologia da Informação.



## 2	Personas


| | Nome | Idade | Descrição |
| --- | --- | --- | --- |
|![](http://icon-icons.com/icons2/11/PNG/256/customer_person_people_woman_you_1627.png)| Dona Marcia | 63 | Uma das sócias do franguinho, responsável pelo atendimento ao cliente e recebimento de pedidos no caixa. É totalmente leiga em relação a tecnologia e resistente às novas mudanças apresentadas com a implementação do sistema. Prefere ter o controle da lanchonete no papel, mesmo que seja trabalhoso e não apresente retorno direto. |
| ![](http://icon-icons.com/icons2/11/PNG/256/person_user_customer_female_people_1690.png)| Mariana | 35 |A sócia mais nova é responsável pela cozinha e, apesar de não ser tão leiga com tecnologia, é de certa forma receosa quanto às mudanças apresentadas, pois já está acostumada com a maneira atual em que trabalha. Prefere que o sistema seja o mais simples possível para que não haja dificuldade na hora de utilizá-lo |



## 3	Minimundo 


A lanchonete Fast Frango tem a necessidade de um sistema que gerencie os pedidos feitos e ajude a controlar o estoque e o caixa. Quando um cliente chega ao estabelecimento e se senta em uma mesa, a atendente vai até ele e anota o pedido escolhido pelo cardápio em um papel, que é entregue à cozinha, para que ele seja preparado. O controle de pedidos será feito através do sistema. O usuário deve passar todos os pedidos para o computador, ou no final do dia, quando o movimento é menos intenso, ou logo depois dele ser anotado.

A fim de que o controle de pedidos possa ser feito, o sistema deve permitir que o usuário cadastre os itens que terão no seu cardápio. Vale lembrar que a lanchonete trabalha com a venda de porções, e por isso, cada item é formado por um ou mais produtos, ou seja, pode ser porção de apenas um produto ou então um combo. Sobre o produto, deseja-se saber apenas o nome. Para o item do cardápio é necessário informar o(s) produto(s) relacionado(s), preço, o peso ou a quantidade e o nome fictício (ex: Porção de frango com batata-frita).

Essa funcionalidade deverá ser integrada com o controle de estoque. Quando o usuário realiza uma compra para a lanchonete e então abastece o estoque, deve ser inserido no sistema o produto relacionado, a data, a quantidade e o preço. Para a retirada do estoque, que acontece quando um pedido é feito, o usuário deve selecionar o produto e a quantidade que saiu. 

Além do estoque, o sistema também deve ser capaz de registrar as despesas da lanchonete. Elas servem para quaisquer gastos eventuais, sejam fixos ou variáveis. Por exemplo: se o usuário quiser inserir o salário dos funcionários para calcular o resultado financeiro do mês, deve ser criada uma despesa. O mesmo acontece para contas de luz e água. Sobre uma despesa, é necessário informar o nome, data e valor.

O sistema também deve contar com as telas de login e telas de relatório. Eles devem ser gerados ao final do dia sobre o valor total recebido, o lucro gerado e a quantidade de pedidos. O sistema deve informar também qual o horário em que houve mais movimento e qual o item do cardápio que mais sai. Os relatórios deverão ser visualizados por Desktop e também por um aplicativo mobile.



## 4	Requisitos de Usuários
### 4.1	Requisitos Funcionais (Histórias de Usuário)


| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | Eu, como gestor da lanchonete, quero acessar o sistema para que consiga cadastrar produtos | Must | 6 |
| RF02 | Eu, como gestor da lanchonete, quero acessar o sistema para que consiga editar produtos | Could | 4 |
| RF03 | Eu, como gestor da lanchonete, quero acessar o sistema para que consiga apagar produtos | Must | 6 |
| RF04 | Eu, como funcionário da lanchonete, quero acessar o sistema para que consiga consultar produtos | Must | 5 |
| RF05 | Eu, como gestor da lanchonete, quero acessar o sistema para que consiga cadastrar itens do cardápio | Must | 6 |
| RF06 | Eu, como gestor da lanchonete, quero acessar o sistema para que consiga editar itens do cardápio | Could| 4 |
| RF07 | Eu, como gestor da lanchonete, quero acessar o sistema para que consiga apagar itens do cardápio | Must| 6 |
| RF08 | Eu, como funcionário da lanchonete, quero acessar o sistema para que consiga consultar itens do cardápio | Must | 5 |
| RF09 | Eu, como funcionário da lanchonete, quero acessar o sistema para que consiga cadastrar despesas | Must | 5 |
| RF10 | Eu, como funcionário da lanchonete, quero acessar o sistema para que consiga remover despesas | Must | 5 |
| RF11 | Eu, como funcionário da lanchonete, quero acessar o sistema para que consiga realizar uma compra para o estoque | Must | 10 |
| RF12 | Eu, como gestor da lanchonete, quero acessar o sistema para consultar o estoque atual | Must | 4 |
| RF13 | Eu, como funcionário da lanchonete, quero acessar o sistema para que consiga realizar uma venda | Must | 10 |
| RF14 | Eu, como gestor da lanchonete, quero acessar o sistema para que consiga gerar relatório mensal de vendas | Want| 8 |


### 4.2	Requisitos Não Funcionais
| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | O sistema não deve permitir entrada de dados inválidos | Must | 2 | Proteção contra erros | Sistema| 
| RNF02 | O sistema deve ter uma interface gráfica simples, com poucos botões e ícones indicativos | Should| 5 | Portabilidade | Funcionalidade |
| RNF03 | O tempo de resposta do sistema deve ser menor que 2 segundos | Should| 4 | Desempenho | Funcionalidade |
| RNF04 | O sistema deve permitir autenticação de usuário através de uma tela de login | Should| 5 | Segurança | Funcionalidade |
| RNF05 | O sistema deve ser responsivo, permitindo o acesso via Browser ou Smartphone | Should| 7 | Portabilidade | Funcionalidade |
| RNF06 | O sistema deve armazenar o histórico de transações de compra e vendas | Should | 4 | Funcionalidade |


### 4.3	Regras de Negócio


| ID | Descrição | Prioridade | 
| --- | --- | --- |
|  |  | |
|  |  | |