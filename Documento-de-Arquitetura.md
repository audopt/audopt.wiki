# Documento de Arquitetura

------------------------------------------------------------------------------------

| Data | Autor(es) | Versão | Descrição |
| :--: | :------: | :-----: | :-------: |
| 22/08/2016 | João Paulo, Vitor Barbosa, Victor Navarro e Jéssica Cristina | 1.0 | Versão Inicial do Documento |

------------------------------------------------------------------------------------

* [1. Introdução](#1-introdução)
* [2. Representação da Arquitetura](#2-representação-da-arquitetura)
* [3. Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)
* [4. Visão de Casos de Uso](#4-visão-de-casos-de-uso)
* [5. Visão Lógica](#5-visão-lógica)

------------------------------------------------------------------------------------

## 1. Introdução

### 1.1 Finalidade

A finalidade deste documento é explicar como será construída a arquitetura da aplicação _Audopt_. Além disso, tem como objetivo mostrar aos interessados as escolhas estruturais e arquiteturais envolvidas no desenvolvimento deste software.

### 1.2 Escopo

O _Audopt_ é um sistema web que tem o objetivo de facilitar a adoção de animais no geral. Isso é feito através da conexão entre os interessados no tema de uma mesma cidade a partir do compartilhamento de informações sobre o assunto.
Este documento tem, portanto, suma importância para o desenvolvimento do _software_. Adicionalmente, é previsto que o mesmo seja atualizado de forma constante, visto que é esperado o crescimento intelectual dos integrantes do grupo acerca de padrões de projeto.

### 1.3 Visão Geral

O documento está estruturado nos seguintes tópicos:
* Introdução;
* Representação da Arquitetura;
* Metas e Restrições de Arquitetura;
* Visão de Casos de Uso;
* Visão Lógica.

## 2. Representação da Arquitetura

O MVC (Model-View-Controller) é um modelo arquitetural que consiste na divisão do sistema em três camadas principais:
* _Model:_ Camada que contém as abstrações das entidades do mundo real, parte fundamental da Orientação a Objetos. Nessa camada, estão diversas validações que interagem com o banco de dados da aplicação.
* _View:_ Camada que é responsável por fornecer o visual da aplicação.  É a camada com a qual o usuário fará sua interação.
* _Controller:_ Camada responsável por implementar as funções de negócio. Efetivamente, é onde a lógica do sistema estará embutida através de diversos métodos.

![](https://raw.githubusercontent.com/wiki/audopt/audopt/images/mvc.png)

## 3. Metas e Restrições de Arquitetura

As restrições presentes no projeto estão descritas abaixo:
* _Ruby on Rails_: A linguagem utilizada no projeto é a _Ruby_, versão 2.3. A mesma é utilizada com o _framework Rails_, versão 4.
* _DRY (Don’t Repeat Yourself)_: Uma das regras do _Ruby_, preza-se pela reutilização de código em diferentes partes do projeto, com o fim de que não haja código duplicado.
* _COC (Convention Over Configuration)_: Essa regra implica que as coisas devem ser implementadas da forma da comunidade, de forma que a todos os desenvolvedores da mesma linguagem possam ter um conhecimento comum sobre o código.
* _REST_: A aplicação será _RESTFUL_, implicando que tudo no sistema é tratado como um recurso que pode ser criado, lido, atualizado e deletado.

## 4. Visão de Casos de Uso

### 4.1. Atores

#### 4.1.1. Usuário

Esse ator é o usuário padrão que acessará o sistema, tendo algumas permissões quando se cadastra no software.

#### 4.1.2. Administrador

Esse ator é representado pelo usuário que tem possui permissões que o usuário comum não possui, não tendo assim, nenhuma restrição no sistema.

### 4.2. Casos de usos

#### 4.2.1. Manter usuário

Esse caso de uso permite que um usuário possa se cadastrar na plataforma, fazendo assim, que os dados sejam guardados no banco de dados do sistema. Com isso, o usuário poderá salvar suas informações relevantes.

#### 4.2.2. Manter animal

Essa função permite que um usuário cadastre um animal, no qual este poderá editar  as informações do animal cadastrado.

#### 4.2.3. Manter comentário

Essa funcionalidade tem como o objetivo a criação, edição e exclusão de um comentário. O comentário poderá ser feito por qualquer membro que é cadastrado no software.

#### 4.2.4. Manter Publicação

Essa aplicação permite que um usuário possa criar, editar, visualizar e excluir uma publicação referente a uma doação, a disponibilidade ou mesmo a denúncia de maus tratos de animais.

#### 4.2.5. Marcar interesse em animal

Essa funcionalidade permite que o usuário marque interesse em uma publicação de um animal  que esteja para adoção, caso o usuário esteja interessado no neste.

#### 4.2.6. Marcar animal como adotado

Essa finalidade permite que o usuário marque uma publicação de um animal como adotado, caso o usuário tenha adotado o bicho.

#### 4.2.7. Pesquisar animal

Esse caso de uso é destinado aos membros que desejam pesquisar uma animal, para ver a disponibilidade de um bicho para  adoção.

#### 4.2.8. Mandar mensagem à um usuário

Essa função permite que um usuário mande mensagens a outro em modo privado, no qual lá poderá ser discutido assuntos sobre adoção e permite que os usuários possam trocar informações, cado eles desejam marcar um encontro para entrega do animal.

#### 4.2.9. Realizar login

Tem como objetivo permitir que  uma pessoa cadastrada possa se logar e ter acesso às informações que foram armazenadas em sua conta.

#### 4.2.10. Denunciar usuário

Essa é usada exclusivamente pelos usuários, no qual permite que seja banido caso tenha infligido a ética do sistema ou ferido a imagem de algum outro usuário.

#### 4.2.11. Ver denúncias de um usuário

Este caso de uso é destinado ao administrador que deseja ver todas as denúncias que um determinado usuário do sistema contém.

#### 4.2.12 Banir usuário

Este caso de uso é destinado ao administrador que deseja banir um usuário do sistema com o objetivo de deixar o ambiente da aplicação saudável a todos os usuários.

## 5. Visão Lógica

### 5.1. Visão Geral

O diagrama de pacotes a ser utilizado nesta aplicação está mostrado na figura abaixo:

![](https://raw.githubusercontent.com/wiki/audopt/audopt/images/diagrama-pacotes.png)

### 5.2. Pacotes de Design Significativos no Ponto de Vista da Arquitetura

#### 5.2.1. View
Este pacote contém todos os arquivos relacionados à visualização do sistema, isto é, toda a parte de interação visual com o usuário se encontrará neste pacote.

#### 5.2.2. Model
Este pacote tem como objetivo definir toda a abstração das classes do sistema. Este pacote também é responsável por realizar a comunicação entre o sistema e o banco de dados.

#### 5.2.3. Controller
Este pacote contém toda a lógica de operações entre a _model_ e a _view_. Este pacote também é responsável por realizar

#### 5.2.4. Database
Este pacote tem como objetivo mapear as modificações realizadas no banco de dados, como a criação de tabelas e atualização de atributos.
