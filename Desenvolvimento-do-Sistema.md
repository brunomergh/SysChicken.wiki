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

