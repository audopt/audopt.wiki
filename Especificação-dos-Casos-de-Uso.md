# Especificação dos Casos de Uso

| Data | Versão | Descrição | Autor(es) |
| :--: | :------: | :-----: | :-------: |
| 25/08/2016 | 1.0 |Introdução, Funcionalidade, Usabilidade, Confiabilidade,Desempenho,Suportabilidade e Restrições de Design | Jéssica Cristina | 

------------------------------------------------------------------------------------

* [1. Introdução](#1-introdução)
* [2. Funcionalidade](#2-funcionalidade)
* [3. Usabilidade](#3-usabilidade)
* [4. Confiabilidade](#4-confiabilidade)
* [5. Desempenho](#5-desempenho)
* [6. Suportabilidade](#6-suportabilidade)
* [7. Restrições de Design](#7-restrições de design)

------------------------------------------------------------------------------------

## 1. Introdução

### 1.1 Finalidade e Escopo

  Este documento almeja definir os requisitos não funcionais e funcionais que circundam o desenvolvimento da aplicação Audopt. Ao fim do documento, deve ser visível para o leitor a forma como o sistema deve operar as funcionalidades previstas.

### 1.2 Definições, Acrônimos e Abreviações

Para as definições, acrônimos e abreviações utilizadas no projeto, é recomendável a leitura do glossário.

### 1.3 Visão Geral

Este documento está estruturado em 7 tópicos, com a introdução:

* Funcionalidade
* Usabilidade
* Confiabilidade
* Desempenho
* Suportabilidade
* Restrições de design

## 2. Funcionalidade

* RF1 - Realizar login:

  O sistema deve permitir o login de um usuário após a criação de uma conta na aplicação.

* RF2 - Cadastrar Animal:

  O sistema deve ser capaz de cadastrar novos animais.

* RF3 - Visualizar Animal:

  O sistema deve ser capaz de fornecer dados sobre um animal.

* RF4 - Editar Animal:

  O sistema deve ser capaz de atualizar informações de um animal.

* RF5- Deletar Animal:

  O sistema deve ser capaz de excluir logicamente um animal.

* RF6 - Criar Publicação:

  O sistema deve ser capaz de fornecer ao usuário um meio de criar publicações.

* RF7 - Visualizar Publicação:

  O sistema deve ser capaz de fornecer dados sobre uma publicação.

* RF8 - Editar Publicação:

  O sistema deve ser capaz de atualizar informações de uma publicação.

* RF9 - Deletar Publicação:

  O sistema deve ser capaz de excluir logicamente uma publicação.

* RF10 - Criar Comentário:

  O sistema deve ser capaz de fornecer ao usuário um meio de criar comentários.

* RF11 - Visualizar Comentário:

  O sistema deve ser capaz de fornecer dados sobre um comentário em uma publicação.

* RF12 - Editar Comentário:

  O sistema deve ser capaz de atualizar informações de um comentário.

* RF13 - Deletar Comentário:

  O sistema deve ser capaz de excluir logicamente um comentário.

* RF14 - Cadastrar Usuário:

  O sistema deve permitir o cadastro de novos usuários.

* RF15 - Visualizar Usuário:

  O sistema deve permitir a visualização dos dados de um usuário.

* RF16 - Editar Usuário:

  O sistema deve ser capaz de permitir ao usuário a edição de suas informações.

* RF17 - Deletar Usuário:

  O sistema deve ser capaz de excluir logicamente um usuário.

* RF18 - Pesquisar Animal:

  O sistema deve permitir que um usuário faça uma busca de animais com palavras-chave que descrevam sua preferência sobre os mesmos.

* RF19 - Denunciar Animal:

  O sistema deve permitir que usuários realizem denúncias contra outros usuários por diversos motivos que devem ser descritos na denúncia. Esse requisito será usado principalmente para evitar casos de maus tratos e abandonos.

* RF20 - Marcar Interesse em Animal:

  O sistema deve permitir que um usuário marque uma publicação como interessante a ele, para que possa retornar a mesma após um período de tempo conveniente para o mesmo e verificar as informações lá contidas.

* RF21 - Marcar Animal como Adotado:

  O sistema deve permitir que o usuário que criou uma publicação sobre o animal marque o mesmo como adotado, para que a publicação possa ser fechada.

* RF22 - Mandar Mensagem à Usuário:

  O sistema deve permitir que usuários troquem mensagens de uma forma similiar a que ocorre com e-mails, para que os mesmos possam discutir sobre o estado e características de animais que estão cadastrados e publicados na aplicação.

## 3. Usabilidade

*O sistema deve contar com uma palheta de cores que forneça um contraste adequado para que pessoas com alguma dificuldade visual sejam capazes de ler sem problemas.

## 4. Confiabilidade

* As informações presentes no Audopt devem estar de acordo com a realidade, para permitir a rastreabilidade dos animais e usuários;
* O sistema deve estar sempre no ar, com exceções de manutenções programadas e noticiadas.

## 5. Desempenho

* O sistema deve ser otimizado para que o envio de uma mensagem entre usuários no mesmo não demore mais do que 10 minutos.

## 6. Suportabilidade

* O sistema será desenvolvido com os padrões de código que são convenção na linguagem Ruby;
* O código da aplicação deve obedecer à folha de estilo definida pela equipe.

## 7. Restrições de Design

O projeto é uma aplicação web que deve ter suporte à orientação a objetos. A linguagem e framework escolhida pela equipe para o projeto que atende esses requisitos é Ruby on Rails.
	Além disso, o padrão Model-View-Controller (MVC) também será utilizado no desenvolvimento do sistema. Esse padrão consiste em separar a aplicação em três camadas:

* Model: responsável por interagir com o banco de dados e modelar os objetos do sistema;
* Controller: responsável pela lógica de negócio da aplicação, contendo as funcionalidades requisitadas pelo cliente
* View: parte visual do sistema, responsável por interagir diretamente com o usuário final.