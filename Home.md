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


A lanchonete Fast Frango tem a necessidade de um sistema que gerencie os pedidos feitos e ajude a controlar o estoque e o caixa. Quando um cliente chega ao estabelecimento e se senta em uma mesa, a atendente vai até ele e anota o pedido escolhido pelo cardápio em um papel, que é entregue à cozinha, para que ele seja preparado. O controle de pedidos será feito através do sistema. O usuário deve passar todos os pedidos para o computador, ou no final do dia, quando o movimento é mais intenso, ou logo depois dele ser anotado.

A fim de que o controle de pedidos possa ser feito, o sistema deve permitir que o usuário cadastre os itens que terão no seu cardápio. Vale lembrar que a lanchonete trabalha com a venda de porções, e por isso, cada item é formado por um ou mais produtos, ou seja, pode ser porção de apenas um produto ou então um combo. Sobre o produto, deseja-se saber apenas o nome. Para o item do cardápio é necessário informar o(s) produto(s) relacionado(s), preço, o peso ou a quantidade e o nome fictício (ex: Porção de frango com batata-frita).

Essa funcionalidade deverá ser integrada com o controle de estoque. Quando o usuário realiza uma compra para a lanchonete e então abastece o estoque, deve ser inserido no sistema o produto relacionado, a data, a quantidade e o preço. Para a retirada do estoque, que acontece quando um pedido é feito, o usuário deve selecionar o produto e a quantidade que saiu. 

Além do estoque, o sistema também deve ser capaz de registrar as despesas da lanchonete. Elas servem para quaisquer gastos eventuais, sejam fixos ou variáveis. Por exemplo: se o usuário quiser inserir o salário dos funcionários para calcular o resultado financeiro do mês, deve ser criada uma despesa. O mesmo acontece para contas de luz e água. Sobre uma despesa, é necessário informar o nome, data e valor.

O sistema também deve contar com as telas de login e telas de relatório. Eles devem ser gerados ao final do dia sobre o valor total recebido, o lucro gerado e a quantidade de pedidos. O sistema deve informar também qual o horário em que houve mais movimento e qual o item do cardápio que mais sai. Os relatórios deverão ser visualizados por Desktop e também por um aplicativo mobile.



## 4	Requisitos de Usuários
### 4.1	Requisitos Funcionais (Histórias de Usuário)


| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | EU, COMO  **QUEM**, QUERO/GOSTARIA/DEVO/POSSO **O QUE**, PARA QUE/DE/PARA **PORQUE/RESULTADO**. | Must | 2 |
| RF02 | EU, COMO usuário, POSSO acessar o sistema PARA QUE consiga realizar uma venda. | Must | 3 |
| RF03 | EU, COMO usuário, POSSO acessar o sistema PARA QUE consiga cadastrar os produtos. | Must | 6 |
| RF04 | EU, COMO cliente, POSSO acessar o sistema PARA QUE consiga consultar os produtos. | Must | 5 |
| RF05 | EU, COMO cliente, POSSO acessar o sistema PARA QUE consiga editar os produtos. | Should | 2 |
| RF06 | EU, COMO cliente, POSSO acessar o sistema PARA QUE consiga apagar os produtos. | Could | 1 |
| RF07 | EU, COMO cliente, POSSO acessar o sistema PARA QUE consiga fechar a conta de uma mesa. | Must | 3 |
| RF08 | EU, COMO cliente, POSSO acessar o sistema PARA QUE consiga gerar relatório de vendas. | Want| 4 |
| RF09 | EU, COMO cliente, POSSO acessar o sistema PARA ver o estoque atual. | Must | 4 |


### 4.2	Requisitos Não Funcionais
| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | Deve ser implementado de forma a facilitar a manutenção. | Must | 1 | Manutenabilidade | Funcionalidade  | 
| RNF02 | O sistema não deve permitir entrada de dados inválidos. | Must | 2 | Proteção contra erros | Sistema| 
| RNF03 | O sistema deve ter uma interface gráfica sugestiva, com poucos botões e ícones indicativos. | Should| 3 | Portabilidade | Funcionalidade |
| RNF04 | O tempo de resposta do sistema deve ser menor que 2 segundos. | Should| 4 | Desempenho | Funcionalidade |
| RNF05 | Autenticação de usuário. | Should| 5 | Segurança | Funcionalidade |
| RNF06 | Os dados precisam ser armazenados para consulta. | Should| 6 | Interoperabilidade | Funcionalidade |
| RNF07 | A interface do sistema deverá se comporta adequadamente independente do front-end que será utilizado para acesso – Browser, Smartphone ou Tablet. | Should| 7 | Usabilidade | Funcionalidade |



### 4.3	Regras de Negócio


| ID | Descrição | Prioridade | 
| --- | --- | --- |
| RN01 | Uma reserva expira quando passadas mais do que 24h de sua comunicação para o cliente. | Must |
| RN02 | Clientes em atraso não podem efetuar nem locações nem reservas. | Should |


# Desenvolvimento do Sistema
## 1.    Análise de Sistemas:
### 1.1  Subsistemas
inserir diagrama dos subsistemas UML
### 1.2  Modelagem de Casos de uso
inserir diagramas dos Casos de Uso (UML) e descrever brevemente.

### 1.3  Modelagem Estrutural (Modelo Conceitual)
** ATENÇO: USAR Notação Entidade-Relacionamentos se estiver fazendo BD2 e o diagrama de classes se estiver fazendo Projeto de Sistemas**
![Alt text](https://github.com/discipbd2/topicos-trabalho/blob/master/sample_MC.png?raw=true "Modelo Conceitual")
### 1.4  Modelagem Comportamental
inserir principais diagramas comportamentais da análise (principalmente, estados)
### 1.5  Dicionário de Dados
[classe/entidade]: [descrição da classe]
    
    _EXEMPLO:_
    _CLIENTE: classe/entidade que representa as informações relativas ao cliente<br>_
    _CPF: atributo que representa o número de Cadastro de Pessoa Física para cada cliente da empresa.<br>_
    


## 2.    Projeto de Sistemas:


### 2.1  Projeto Arquitetural 

#### 2.1.1   Plataforma de Implementação e Tecnologias

O sistema será web, pois existem diversas ferramentas para auxiliar na montagem da interface, facilitando o foco dos desenvolvedores para o back-end. Como tecnologia iremos usar o Java 8 para o back-end, Hibernate para conexão com o Banco de Dados(Postgre) e HTML5, CSS e Javascript para criar a interface com o usuário.


#### 2.1.2   Atributos de Qualidade e Táticas

 CATEGORIAS | RNF'S | TÁTICAS | 
| --- | --- | --- |
| Manutenibilidade | RNF01| Aplicar o padrão MVC. |  
| Proteção contra erros| RNF02| Validação de campos. |  
| Desempenho | RNF03| Deverá ser usado o Java, pois permite o uso de bibliotecas gráficas para a criação rápida de interfaces, poucos ícones e textos na mesma tela, ícones sugestivos. |
| Desempenho | RNF04| Aumentar eficiência computacional |
| Segurança | RNF05| Deve-se ter uma página inicial para que seja possível o usuário efetuar o login. |
| Interoperabilidade | RNF06 | Integração com sistema do Banco de dados para armazenar os dados. |
| Usabilidade | RNF07 | Uso de Design responsivo nas interfaces gráficas. |

#### 2.1.3   Arquitetura de Software
![Alt text](http://oi65.tinypic.com/ofxa3o.jpg "Diagrama de Classe com MVC")


### 2.2. Projeto Detalhado
OBS: repetir as seções abaixo para cada subsistema
#### 2.2.1.   Projeto da Lógica de Negócio
##### Projeto do Domínio
apresentar diagrama de classes do domínio
##### Projeto da Aplicação
apresentar diagramas de sequência e mapeamento dos casos de uso para classes
#### 2.2.2.  Projeto da Interface com Usuário
##### Projeto da Visão

Esta seção é responsável por apresentar as telas que o Sistema deve conter. [Clique aqui](https://drive.google.com/open?id=0BzHjGzGmE46AME41VzdwNktYaXM) para acessar o protótipo.


##### Projeto da Interação Humana
apresentar diagrama de classes da IU com controladores e diagrama de sequências. Apresentar diagrama com estados de navegação.
#### 2.2.3.  Projeto da Persistência de Dados
apresentar classes de acesso ao banco de dados. apresentar diagramas de sequência.

#### 2.4.   Padrões
##### Padrões Arquiteturais
##### Padrões de Projeto

No diagrama abaixo é destacado o padrão de projeto método fábrica que foi utilizado para melhorar a coesão e diminiuir o acoplamento entre as clases do sistema. O pode-se notar a classe FabricaDeFormatos cria os objetos FormatoPng, FormatoJpeg e FormatoGif tirando a dependencia entre a classes Main e essas classes. Vale ressaltar que o padrão utiliza um Interface Formato para diminiuir o acoplamento entre as classes.

![Alt text](https://github.com/felipefo/poo2/blob/master/Padroes_de_Projeto/Cria%C3%A7%C3%A3o/metodo_fabrica/ImagemMetodoFabrica/padrao_metodo_fabrica_conversao_imagem.png)


O padrão foi utilizado para resolver o problema de .....

O padrão foi utilizado para resolver o problema de .....



# Diário de Bordo

o grupo deve apresentar semanalmente um relato da atividade do grupo. O relato pode conter qualquer tipo de informação (fotos, vídeos) que possam auxiliar no entendimento das atividades do grupo.

OBS: organize o diário para que não se misture com a documentação. de preferência, coloque-o em outra página.

**FORMATACAO NO GIT:** https://help.github.com/articles/basic-writing-and-formatting-syntax/
