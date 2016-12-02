# Tabela de Versões

|Ator|Data|Versão|Alteração|
|----|----|----|----|
| Jéssica Cristina | 24/11/2016 | 1.0 | Criação do documento e definição dos padrões |
| Jéssica Cristina| 24/11/2016 | 2.0 | Adição de imagens dos códigos dos padrões |
| Vítor Barbosa | 01/12/2016 | 3.0 | Adição do Polimorfismo |

------------------------------------------------------------------------------------

* [1. Introdução](#1-introdução)
* [2. Padrões GRASP](#2-padrões grasp)

------------------------------------------------------------------------------------

## 1. Introdução

Os padrões GRASP são de suma importância para a estruturação do sistema que está sendo desenvolvido. Tais padrões buscam fornecer diretrizes para a construção de uma aplicação bem estruturada e que possa se adaptar facilmente diante de necessidades de mudanças.  As consequências que os padrões proporciona é um código mais organizado, de fácil manutenção e principalmente, a compreensão do código por diferentes desenvolvedores.
	Pensando nesses pontos positivos, foram usado alguns padrões, que melhor se encaixava no sistema Audopt, para que se possa adaptar às necessidades do software.

## 2. Padrões GRASP

### 2.1 Creator

O padrão creator tem como função permitir que uma classe tenha a responsabilidade de criar instâncias de outras classes. Esse padrão se aplica a procedimento a seguir:

Suponha que existam duas classes A e B, no qual uma classe será responsável por criar instância da outra , para que isso ocorra, alguma das seguintes condições tem que acontecer:

* B agrega objetos da classe A;

* B contém objetos da classe A;

* B registra instância da classe A;

* B usa muitos objetos da classe A;

* B possui os dados usados para inicializar A.

Percebendo as necessidades do sistema, foi aplicado o padrão creator, para que se pudesse solucionar tais necessidades. Segue abaixo como foi utilizado no sistema Audopt:

![Creator](https://raw.githubusercontent.com/wiki/audopt/audopt/creator.jpg)

### 2.2 Expert

O padrão Expert tem como função resolver problemas de atribuições de responsabilidade, tais responsabilidade são obrigações de um tipo ou de uma classe, essa atribuições podem ser algo como fazer algo a si mesmo, ou iniciar ações em outros projetos, controlar ou coordenar atividades em outros objetos, entre outros. Assim, o padrão Expert  possui informações para executar tais tarefas para o melhoramento do código.  Abaixo vê-se com foi aplicado no  nosso projeto:

![Expert](https://raw.githubusercontent.com/wiki/audopt/audopt/Expert.jpg)

### 2.3 Invenção Pura

O padrão inversão pura é considerado como uma parte da camada de serviços de altos níveis principalmente em OO. A inversão pura são objetos centrados na funcionalidades que serão e foram implementadas, assim são criados objetos mais genéricos e reutilizáveis, nas classes que são inventadas, permitindo que haja um melhoramento no acoplamento e na coesão do código. Segue como foi aplicado na aplicação:

![Invenção Pura](https://raw.githubusercontent.com/wiki/audopt/audopt/Inven%C3%A7%C3%A3o%20Pura.jpg)

### 2.4 High Cohesion

Esse padrão tem como utilidade em facilitar a compreensão do projeto, no qual simplifica as atividades de manutenção e favorecendo indiretamente o baixo acoplamento, no qual permite uma facilidade na reutilização do programa.	
Assim, pensando em como manter a complexidade sob controle, facilitar a reutilização do programa e também como não afetar as classes frágeis com tantas modificações, foi utilizado esse padrão para melhorar ainda mais os sistema desenvolvido. Abaixo segue o como foi utilizado o padrão High Cohesion  no software:

![High Cohesion](https://raw.githubusercontent.com/wiki/audopt/audopt/High%20Cohesion.jpg)

### 2.5. Polimorfismo

Com a aplicação dos [padrões GoF](https://github.com/audopt/audopt/wiki/Padr%C3%B5es-GoF) no projeto, outros padrões GRASP puderam ser evidenciados, como o polimorfismo. Este padrão é aplicado no padrão comportamental Template Method, onde a classe abstrata SortTemplate define a estrutura do método de ordenação das publicações da aplicação e fica a cargo das classes filhas implementar os passos contidos neste algoritmo de ordenação, como mostra a imagem abaixo:

![tm](https://github.com/audopt/audopt/wiki/images/template-method.png)