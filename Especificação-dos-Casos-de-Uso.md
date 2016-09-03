# Especificação dos Casos de Uso

| Data | Versão | Descrição | Autor(es) |
| :--: | :------: | :-----: | :-------: |
| 23/08/2016 | 1.0 | Introdução e Especificação dos Casos de Uso | Jéssica Cristina | 

------------------------------------------------------------------------------------

* [1. Introdução](#1-introdução)
* [2. Especificação dos Casos de Uso](#2-especificação dos casos de uso)

------------------------------------------------------------------------------------

## 1. Introdução

A finalidade deste documento é especificar os casos de uso levantados, a fim de se detalhar o funcionamento para servir de base para a implementação dos mesmos.

### 1.1 Visão Geral

O presente documento se encontra organizado, de forma em que primeiro se estabelece uma pequena visão sobre o caso de uso, e então são citados os fluxos presentes, as regras de negócio, as condições e demais informações necessárias para que sejam entendidos cada um dos casos de uso.

## 2. Especificação dos Casos de Uso
### 2.1 Manter usuário
#### 2.1.1 Breve descrição
  Este caso de uso é responsável pela criação e deleção de usuários na aplicação, assim como a possibilidade de edição e visualização destes usuários.

### 2.1.2 Fluxo de eventos
##### 2.2.2.1 Fluxo principal

  a. O usuário clica em criar conta

  b. O usuário insere as informações necessárias

  c. O usuário clica em salvar [FE01]

  d. O caso de uso é encerrado

##### 2.1.2.2 Fluxo alternativos
  1. [FA01] Editar informações do usuário

    a. O usuário clica em “Editar meu perfil”

    b. O usuário insere as informações necessárias

    c. O usuário clica em “Salvar” [FE01]

    d. O caso de uso é encerrado

  2. [FA02] Visualizar usuário

    a. O usuário clica no perfil do usuário

    b. O usuário visualiza as informações do usuário correspondente
 
    c. O caso de uso é encerrado 

  3. [FA03] Excluir usuário

    a. O usuário clica em “Excluir conta”

    b. O sistema pergunta se o usuário deseja realmente excluir sua conta

    c. A conta é deletada
 
    d. O caso de uso é encerrado

##### 2.1.2.3 Fluxo de exceção

  1. [FE01] O usuário insere informações inválidas no formulário


    a. O sistema retorna uma mensagem de erro

    b. O sistema retorna o usuário ao passo 2.1.2.1.b

### 2.1.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
| Nome | Texto com no máximo 200 caracteres | Sim |
| Email | Texto com o formato “exemplo@dominio” | Sim |
| Senha |Texto com no mínimo 8 caracteres ou dígitos  | Sim |
| Endereço| Texto com no máximo 300 caracteres | Sim |
| Telefone | Campo numérico no formato “(00) 12345-6789” | Sim |
| Data de nascimento | Campo numérico no formato “dd/mm/aaaa” |Sim |

### 2.1.4 Condições prévias

Este caso de uso não possui condições prévias. 

### 2.1.5 Condições posterior

* O usuário é cadastrado na aplicação.

### 2.2 Manter animal
#### 2.2.1 Breve descrição
 Este caso de uso é responsável pela criação e deleção de usuários na aplicação, assim como a possibilidade de edição e visualização destes usuários.

### 2.2.2 Fluxo de eventos
##### 2.2.2.1 Fluxo principal
  
  a. O usuário clica em “cadastrar animal”

  b. O usuário insere as informações relativas ao animal

  c. O usuário clica em “salvar”

  d. O caso de uso é encerrado

##### 2.2.2.2 Fluxo alternativos

  1. [FA01] Editar informações do animal

    a. O usuário clica em “Editar informações do animal”

    b. O usuário insere as informações necessárias
 
    c. O usuário clica em “Salvar” [FE01]

    d. O caso de uso é encerrado

  2. [FA02] Visualizar animal

    a. O usuário clica no registro do animal

    b. O usuário visualiza as informações do animal
 
    c. O caso de uso é encerrado

  3. [FA03] Excluir animal

    a. O usuário clica em “Excluir animal”

    b. O sistema pergunta se o usuário deseja realmente excluir o animal

    c. O registro do animal é deletado
 
    d. O caso de uso é encerrado

##### 2.2.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.2.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
||||
||||
||||
||||
||||
||||
||||

### 2.2.4 Condições prévias

### 2.2.5 Condições posterior

*

### 2.3 Manter cometário
#### 2.3.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.3.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.3.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.3.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
||||

### 2.3.4 Condições prévias

### 2.3.5 Condições posterior

*

### 2.4 Manter publicação
#### 2.4.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.4.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.4.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.4.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
||||
||||

### 2.4.4 Condições prévias

### 2.4.5 Condições posterior

*

### 2.5 Manter interesse em animal
#### 2.5.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.5.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.5.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.5.3 Regras de negócio


### 2.5.4 Condições prévias

### 2.5.5 Condições posterior

*

### 2.6 Marcar animal como adotado
#### 2.6.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.6.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.6.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.6.3 Regras de negócio


### 2.6.4 Condições prévias

### 2.6.5 Condições posterior

*

### 2.7 Pesquisar animal
#### 2.7.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.7.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.7.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.7.3 Regras de negócio

### 2.7.4 Condições prévias

### 2.7.5 Condições posterior

*

### 2.8 Mandar mensagem à um usuário
#### 2.8.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.8.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.8.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.8.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
||||
||||
||||
||||
||||
||||
||||

### 2.8.4 Condições prévias

### 2.8.5 Condições posterior

*

### 2.9 Realizar login
#### 2.9.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.9.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.9.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.9.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
||||
||||

### 2.9.4 Condições prévias

### 2.9.5 Condições posterior

*

### 2.10 Denunciar usuário 
#### 2.10.1 Breve descrição

  a. 

  b. 

  c. 

  d. 

##### 2.10.2.2 Fluxo alternativos
  1. 

    a. 

    b. 

    c. 

    d. 

  2. [FA02] 

    a. 

    b. 
 
    c.  

  3. [FA03] 

    a. 

    b. 

    c. 
 
    d. 

##### 2.10.2.3 Fluxo de exceção

  1. [FA01]

    a.

    b.

### 2.10.3 Regras de negócio


### 2.10.4 Condições prévias

### 2.10.5 Condições posterior

*