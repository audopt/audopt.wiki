# Tabela de Versões

|Ator|Data|Versão|Alteração|
|----|----|----|----|
| Vítor Barbosa | 01/11/2016 | 1.0 | Criação do documento e definição dos padrões |
| Vítor Barbosa | 01/11/2016 | 2.0 | Adição de imagens da modelagem e código dos padrões |

Abaixo se encontram os padrões GoF aplicados ao projeto:

* [1. Memento](#1-memento)
* [2. Singleton](#2-singleton)
* [3. Template Method](#3-template-method)
* [4. Mediator](#4-mediator)

## 1. Memento
### 1.1. Definição
Este padrão estabelece "versões" de um mesmo objeto, de forma a facilitar a recuperação de versões anteriores deste objeto.

### 1.2. Problema
Uma notícia de um evento pode ocorrer de formas periódicas, mudando apenas a data do mesmo. Desta forma, manter uma mesma notícia em uma versão diferente pode ser algo bom a ser feito. Deste modo, o problema seria melhorar a rastreabilidade de uma notícia, visto que essa se perde ao ser atualizada.

### 1.3. Modelagem
![memento-mod](https://raw.githubusercontent.com/wiki/audopt/audopt/images/memento-mod.png)

### 1.4. Código
![memento-code](https://raw.githubusercontent.com/wiki/audopt/audopt/images/memento-code.png)

## 2. Singleton
### 2.1. Definição
Este padrão tem como objetivo permitir apenas uma instância de uma classe e fornecer meios para que outras classes acessem esse mesma insância.

### 2.2. Problema
Contar quantas adoções já haviam ocorrido até o momento não era responsabilidade de nenhuma entidade do sistema. Além disso, utilizar uma variável global para resolver este problema não é uma solução muito efetiva em termos de segurança.

### 2.3. Modelagem
![singleton-mod](https://raw.githubusercontent.com/wiki/audopt/audopt/images/singleton-mod.png)

### 2.4. Código
![singleton-code](https://raw.githubusercontent.com/wiki/audopt/audopt/images/singleton-code.png)

## 3. Template Method
### 3.1. Definição
Este padrão tem como objetivo definir o esqueleto de um algoritmo e postergar alguns passos deste algoritmo para subclasses, de modo que não ocorra nenhuma mudança na estrutura do algoritmo base.

### 3.2. Problema
Encontrar uma forma de ordenar as publicações de maneira mais otimizada e por diversos filtros, como data, autor, animal adotado, animal castrado, animal vacinado, entre outros filtros.

### 3.3. Modelagem
![template-mod](https://raw.githubusercontent.com/wiki/audopt/audopt/images/template-mod.png)

### 3.4. Código
![template-code](https://raw.githubusercontent.com/wiki/audopt/audopt/images/template-code1.png)
![template-code](https://raw.githubusercontent.com/wiki/audopt/audopt/images/template-code2.png)

## 4. Mediator
### 4.1. Definição
Este padrão tem como principal objetivo diminuir a complexidade de relacionamentos entre objetos, garantindo que os objetos fiquem mais livres para sofrer mudanças. Também facilita a introdução de novos tipos de objetos a este relacionamento. Além disso, este padrão permite a centralização da lógica de controle de comunicação entre os objetos

### 4.2. Problema
Enviar mensagens padrão para o usuário quando uma nova publicação fosse criada, para que os usuários pudessem receber informações dos animais que foram colocados para adoção.

### 4.3. Modelagem
![mediator-mod](https://raw.githubusercontent.com/wiki/audopt/audopt/images/mediator-mod.png)

### 4.4. Código
![mediator-code](https://raw.githubusercontent.com/wiki/audopt/audopt/images/mediator-code.png)