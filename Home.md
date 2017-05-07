# TRABALHO INTEGRADO: SysChicken

Trabalho desenvolvido durante a disciplina de:
- Projeto de Sistemas


**INTEGRANTES DO GRUPO:** 
- Bruno Dell'Orto Mergh
- Gabriela Pontes Breder<br>

        
# Sumário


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


# Desenvolvimento do Sistema
## 1.    Análise de Sistemas:
### 1.1  Subsistemas
inserir diagrama dos subsistemas UML
### 1.2  Modelagem de Casos de uso
inserir diagramas dos Casos de Uso (UML) e descrever brevemente.

### 1.3  Modelagem Estrutural (Modelo Conceitual)

![](http://i.imgur.com/Lakuk5U.jpg)

### 1.4  Modelagem Comportamental
inserir principais diagramas comportamentais da análise (principalmente, estados)
### 1.5  Dicionário de Dados
[classe/entidade]: [descrição da classe]
    
    _EXEMPLO:_
    _CLIENTE: classe/entidade que representa as informações relativas ao cliente<br>_
    _CPF: atributo que representa o número de Cadastro de Pessoa Física para cada cliente da empresa.<br>_
    


## 2.    Projeto de Sistemas:


### 2.1  Projeto Arquitetural 

### 2.1.1   Plataforma de Implementação e Tecnologias

Como descrito no minimundo, a lanchonete em questão apresenta as seguintes características que foram levadas em consideração para a escolha das tecnologias:
- Trata-se uma lanchonete pequena, que possui apenas 1 computador
- O sistema deve permitir o controle de vendas e gerar relatórios. Para isso, é necessário que os dados sejam persistidos em um banco de dados
- A interface deve ser simples, pois os usuários são pessoas leigas em relação à tecnologia

Dadas essas características, optou-se pela implementação de um sistema web, apesar de existir apenas 1 computador. Essa decisão foi tomada levando em consideração que o sistema pode vir a se tornar um produto também para outras microempresas. Além disso, foi pensado também na possível expansão da lanchonete, facilitando a implementação e manutenção, caso existam vários outros computadores.

A linguagem utilizada será Python, por se tratar de uma linguagem simples e rápida para o desenvolvimento, juntamente com HML5, CSS e JavaScript para a interface web com o usuário, além do framework Django. Para a conexão com o banco de dados Postgre, será utilizado o Hibernate.


### 2.1.2   Atributos de Qualidade e Táticas
## Táticas: estão corretas porém muito simples. Vejam o catálogo de táticas na apostila.

 CATEGORIAS | RNF'S | TÁTICAS | 
| --- | --- | --- |
| Manutenibilidade | RNF01| Aplicar o padrão MVC. |  
| Proteção contra erros| RNF02| Validação de campos. |  
| Desempenho | RNF03| Deverá ser usado o Java, pois permite o uso de bibliotecas gráficas para a criação rápida de interfaces, poucos ícones e textos na mesma tela, ícones sugestivos. |
| Desempenho | RNF04| Aumentar eficiência computacional |
| Segurança | RNF05| Deve-se ter uma página inicial para que seja possível o usuário efetuar o login. |
| Interoperabilidade | RNF06 | Integração com sistema do Banco de dados para armazenar os dados. |
| Usabilidade | RNF07 | Uso de Design responsivo nas interfaces gráficas. |

### 2.1.3   Arquitetura de Software
## Arquitetura: simples e sem descrição e justificativa
![](http://i.imgur.com/okRAuHK.jpg)


### 2.2. Projeto Detalhado
OBS: repetir as seções abaixo para cada subsistema
#### 2.2.1.   Projeto da Lógica de Negócio
#### Projeto do Domínio
apresentar diagrama de classes do domínio
#### Projeto da Aplicação
apresentar diagramas de sequência e mapeamento dos casos de uso para classes
### 2.2.2.  Projeto da Interface com Usuário
### Projeto da Visão

Esta seção é responsável por apresentar as telas que o Sistema deve conter. [Clique aqui](https://drive.google.com/open?id=0BzHjGzGmE46AS2tfblhoLUNMWmM) para acessar o protótipo.


### Projeto da Interação Humana
apresentar diagrama de classes da IU com controladores e diagrama de sequências. Apresentar diagrama com estados de navegação.
### 2.2.3.  Projeto da Persistência de Dados
apresentar classes de acesso ao banco de dados. apresentar diagramas de sequência.

### 2.4.   Padrões
### Padrões Arquiteturais
### Padrões de Projeto

No diagrama abaixo é destacado o padrão de projeto método fábrica que foi utilizado para melhorar a coesão e diminiuir o acoplamento entre as clases do sistema. O pode-se notar a classe FabricaDeFormatos cria os objetos FormatoPng, FormatoJpeg e FormatoGif tirando a dependencia entre a classes Main e essas classes. Vale ressaltar que o padrão utiliza um Interface Formato para diminiuir o acoplamento entre as classes.

![Alt text](https://github.com/felipefo/poo2/blob/master/Padroes_de_Projeto/Cria%C3%A7%C3%A3o/metodo_fabrica/ImagemMetodoFabrica/padrao_metodo_fabrica_conversao_imagem.png)


O padrão foi utilizado para resolver o problema de .....

O padrão foi utilizado para resolver o problema de .....



# Diário de Bordo

o grupo deve apresentar semanalmente um relato da atividade do grupo. O relato pode conter qualquer tipo de informação (fotos, vídeos) que possam auxiliar no entendimento das atividades do grupo.

OBS: organize o diário para que não se misture com a documentação. de preferência, coloque-o em outra página.

**FORMATACAO NO GIT:** https://help.github.com/articles/basic-writing-and-formatting-syntax/
