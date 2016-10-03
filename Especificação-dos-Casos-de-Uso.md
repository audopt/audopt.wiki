# Especificação dos Casos de Uso

| Data | Versão | Descrição | Autor(es) |
| :--: | :------: | :-----: | :-------: |
| 23/08/2016 | 1.0 | Introdução e Especificação dos Casos de Uso | Jéssica Cristina |
| 02/10/2016 | 2.0 | Caso de Uso "Ver denúncias de um usuário" | Vítor Barbosa |
| 03/10/2016 | 3.0 | Caso de Uso "Banir usuário" | Vítor Barbosa |

------------------------------------------------------------------------------------

* [1. Introdução](#1-introdu%C3%A7%C3%A3o)
* [2. Especificação dos Casos de Uso](#2-especifica%C3%A7%C3%A3o-dos-casos-de-uso)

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
#### 2.2.2.1 Fluxo principal

  a. O usuário clica em criar conta

  b. O usuário insere as informações necessárias

  c. O usuário clica em salvar [FE01]

  d. O caso de uso é encerrado

#### 2.1.2.2 Fluxo alternativos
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

#### 2.1.2.3 Fluxo de exceção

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

### 2.1.5 Condições posteriores
* O usuário é cadastrado na aplicação.

### 2.2 Manter animal
#### 2.2.1 Breve descrição
 Este caso de uso é responsável pela criação e deleção de usuários na aplicação, assim como a possibilidade de edição e visualização destes usuários.

### 2.2.2 Fluxo de eventos
#### 2.2.2.1 Fluxo principal
  
  a. O usuário clica em “cadastrar animal”

  b. O usuário insere as informações relativas ao animal

  c. O usuário clica em “salvar”

  d. O caso de uso é encerrado

#### 2.2.2.2 Fluxo alternativos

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

#### 2.2.2.3 Fluxo de exceção

  1. O usuário insere informações inválidas no formulário de cadastro

    a. O sistema retorna uma mensagem de erro

    b. O sistema retorna o usuário ao passo 2.2.2.1.b


### 2.2.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
| Nome | Texto com no máximo 200 caracteres | Sim |
| Tipo | Texto com no máximo 80 caracteres | Sim |
| Raça | Texto com no máximo 50 caracteres | Sim |
| Vacinado | “Sim” ou “Não” | Sim |
| Castrado | “Sim” ou “Não” | Sim |
| Sexo | Texto com no máximo 1 caractere | Sim |
| Tamanho | Texto com no máximo 20 caracteres | Sim |

### 2.2.4 Condições prévias

* O usuário deve estar logado no sistema

### 2.2.5 Condições posteriores

* O animal será cadastrado no sistema

### 2.3 Manter comentário
#### 2.3.1 Breve descrição

Este caso de uso é responsável pela criação e deleção de usuários na aplicação, assim como a possibilidade de edição e visualização destes usuários.

### 2.3.2 Fluxo de eventos
#### 2.3.2.1 Fluxo principal

  a. O usuário clica em “criar comentário”

  b. O usuário insere as informações relativas ao comentário

  c. O usuário clica em “salvar” [FE01]

  d. O caso de uso é encerrado

#### 2.3.2.2 Fluxo alternativos

  1. [FA01] Editar comentário

    a. O usuário clica em “Editar comentário”

    b. O usuário insere as informações necessárias

    c. O usuário clica em “Salvar” [FE01]

    d. O caso de uso é encerrado

  2. [FA02] Visualizar comentário

    a. O usuário clica na publicação desejada

    b. O usuário clica em “Ver comentários”
 
    c. O usuário visualiza os comentários relativos à publicação

    d. O caso de uso é encerrado

  3. [FA03] Excluir comentário

    a. O usuário clica em “Excluir comentário”

    b. O sistema pergunta se o usuário deseja realmente excluir o comentário

    c. O comentário é deletado
 
    d. O caso de uso é encerrado

#### 2.3.2.3 Fluxo de exceção

  1. O usuário insere informações inválidas no formulário de cadastro

    a. O sistema retorna uma mensagem de erro

    b. O sistema retorna o usuário ao passo 2.3.2.1.b

### 2.3.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
| Texto | Texto com no máximo 240 caracteres | Sim |

### 2.3.4 Condições prévias

* O usuário deve estar logado no sistema
* Pelo menos uma publicação deve existir

### 2.3.5 Condições posteriores

* O comentário é criado 

### 2.4 Manter publicação
#### 2.4.1 Breve descrição

Este caso de uso é responsável pela criação e deleção de usuários na aplicação, assim como a possibilidade de edição e visualização destes usuários.

### 2.4.2 Fluxo de eventos
#### 2.4.2.1 Fluxo principal

  a. O usuário clica em “criar publicação”

  b. O usuário insere as informações relativas à publicação

  c. O usuário clica em “salvar” [FE01]

  d. O caso de uso é encerrado

#### 2.4.2.2 Fluxo alternativos
  
1. [FA01] Editar publicação

    a. O usuário clica em “Editar publicação”

    b. O usuário insere as informações necessárias

    c. O usuário clica em “Salvar” [FE01]

    d. O caso de uso é encerrado

  2. [FA02] Visualizar publicação

    a. O usuário clica na publicação desejada

    b. O usuário visualiza a publicação
 
    c. O caso de uso é encerrado

  3. [FA03] Excluir publicação

    a. O usuário clica em “Excluir publicação”

    b. O sistema pergunta se o usuário deseja realmente excluir a publicação

    c. A publicação é deletada
 
    d. O caso de uso é encerrado

#### 2.4.2.3 Fluxo de exceção

  1. O usuário insere informações inválidas no formulário de cadastro

    a. O sistema retorna uma mensagem de erro

    b. O sistema retorna o usuário ao passo 2.4.2.1.b

### 2.4.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
| Texto | Texto com no máximo 240 caracteres | Sim |
| Localização | Texto com no máximo 300 caracteres | Sim |

### 2.4.4 Condições prévias

* O usuário deve estar logado

### 2.4.5 Condições posteriores

* A publicação será criada

### 2.5 Marcar interesse em animal
#### 2.5.1 Breve descrição

Este caso de uso é responsável por demonstrar o interesse por parte do usuário em um animal específico.

### 2.5.2 Fluxo de eventos
#### 2.5.2.1 Fluxo principal

  a. O usuário procura a  publicação com o animal desejado [FE01] 

  b. O usuário clica em “tenho interesse” na publicação

  c. O animal é colocado na lista de interesse do usuário

  d. O caso de uso é encerrado

#### 2.5.2.2 Fluxo alternativos

  Este caso de uso não possui fluxos alternativos.

#### 2.5.2.3 Fluxo de exceção

  1. [FE01] Publicação não encontrada

    a. A pesquisa não retorna nenhuma publicação

    b. O usuário volta para a página anterior

### 2.5.3 Regras de negócio

Este caso de uso não possui regras de negócio.

### 2.5.4 Condições prévias

* Uma publicação deve existir
* Um animal deve existir
*O usuário deve estar logado no sistema

### 2.5.5 Condições posteriores

* A publicação contendo o animal é portada para a lista de interesse do usuário

### 2.6 Marcar animal como adotado
#### 2.6.1 Breve descrição

Este caso de uso é responsável pela possibilidade de marcar um animal em uma publicação como já adotado.

### 2.6.2 Fluxo de eventos
#### 2.6.2.1 Fluxo principal

  a. O usuário procura a  publicação com o animal a ser marcado [FE01]

  b. O usuário marca o animal como adotado

  c. O caso de uso é encerrado

#### 2.6.2.2 Fluxo alternativos
  
  Este caso de uso não possui fluxos alternativos.

#### 2.6.2.3 Fluxo de exceção

  1. [FE01] Publicação não encontrada

    a. A pesquisa não retorna nenhuma publicação

    b. O usuário volta para a página anterior

### 2.6.3 Regras de negócio

Este caso de uso não possui regras de negócio.

### 2.6.4 Condições prévias

* O usuário deve estar logado no sistema
* Uma publicação deve existir
* Um animal deve existir

### 2.6.5 Condições posteriores

* O publicação é portada para a lista de animais adotados

### 2.7 Pesquisar animal
#### 2.7.1 Breve descrição

Este caso de uso é destinado ao usuário que deseja pesquisar um animal específico.

### 2.7.2 Fluxo de eventos
#### 2.7.2.1 Fluxo principal

  a. O usuário clica no campo de pesquisa

  b. O usuário insere as informações da pesquisa

  c. O usuário clica em “pesquisar” [FE01]

  d. O caso de uso é encerrado

#### 2.7.2.2 Fluxo alternativos
  Este caso de uso não possui fluxos alternativos. 

#### 2.7.2.3 Fluxo de exceção

  1. [FE01] Pesquisa não retorna nenhum resultado

    a. A pesquisa não retorna nenhuma publicação

    b. O usuário volta para a página anterior

### 2.7.3 Condições prévias

* O usuário deve estar logado no sistema
* Um animal deve existir

### 2.7.4 Condições posteriores

* Caso a pesquisa retorne um resultado, o animal será exibido

### 2.8 Mandar mensagem à um usuário
#### 2.8.1 Breve descrição

Este caso de uso é destinado ao usuário que deseja mandar uma mensagem a outro usuário com o objetivo de coletar maiores informações sobre um animal que este tem interesse.

### 2.8.2 Fluxo de eventos
#### 2.8.2.1 Fluxo principal

  a. O usuário clica no perfil do usuário que deseja mandar uma mensagem

  b. O usuário clica em “Mandar mensagem”

  c. O usuário digita a mensagem

  d. O usuário clica em “Enviar”
 
  e. O caso de uso é encerrado

#### 2.8.2.2 Fluxo alternativos

  Este caso de uso não possui fluxos alternativos.

#### 2.8.2.3 Fluxo de exceção

 Este caso de uso não possui fluxos de exceção.

### 2.8.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
| Texto | Texto com no máximo 240 caracteres | Sim |

### 2.8.4 Condições prévias

* O usuário deve estar logado no sistema
* O usuário no qual a mensagem será enviada deve existir

### 2.8.5 Condições posteriores

* O destinatário irá receber a mensagem

### 2.9 Realizar login
#### 2.9.1 Breve descrição

Este caso de uso é destinado ao usuário que deseja entrar na aplicação e usufruir de suas funcionalidades.

### 2.9.2 Fluxo de eventos
#### 2.9.2.1 Fluxo principal

  a. O usuário insere o endereço eletrônico da aplicação

  b. O usuário clica em “Login” [FA01]

  c. O usuário insere as informações relativas ao login

  d. O usuário clica em “Entrar” [FE01]

  e. O caso de uso é encerrado

#### 2.9.2.2 Fluxo alternativos

  1. [FA01] O usuário não possui cadastro no sistema

    a. O usuário clica em “Cadastrar”

    b. O usuário é redirecionado para a página de cadastro

#### 2.9.2.3 Fluxo de exceção

  1. [FE01] O usuário insere informações inválidas no formulário

    a. O sistema exibe uma mensagem de erro

    b. O sistema retorna o usuário ao passo 2.9.2.1.c

### 2.9.3 Regras de negócio

| Nome do campo | Formato| Obrigatoriedade | 
| :--: | :------: | :-----: | 
| Email | Texto no formato “exemplo@dominio” | Sim |
| Senha | Texto com no mínimo 8 caracteres ou digitos | Sim |

### 2.9.4 Condições prévias

Este caso de uso não possui condições prévias.

### 2.9.5 Condições posteriores

* O usuário entrará no sistema.

### 2.10 Denunciar usuário 
#### 2.10.1 Breve descrição

Este caso de uso é destinado ao usuário que deseja denunciar outro usuário da aplicação por motivos relacionados a maus tratos de animais.

### 2.10.2 Fluxo de eventos
#### 2.10.2.1 Fluxo principal

  a. O usuário clica no perfil do usuário que deseja denunciar

  b. O usuário clica em “Denunciar”

  c. O caso de uso é encerrado

#### 2.10.2.2 Fluxo alternativos

 Este caso de uso não possui fluxos alternativos.

#### 2.10.2.3 Fluxo de exceção

 Este caso de uso não possui fluxos de exceção.

### 2.10.3 Regras de negócio

Este caso de uso não possui regras de negócio.

### 2.10.4 Condições prévias

* O usuário deve estar logado no sistema
* O usuário a ser denunciado deve existir
### 2.10.5 Condições posteriores

* O usuário será denunciado

### 2.11 Ver denúncias de um usuário 
#### 2.11.1 Breve descrição

Este caso de uso é destinado ao administrador que deseja ver todas as denúncias que um determinado usuário do sistema contém.

### 2.11.2 Fluxo de eventos
#### 2.11.2.1 Fluxo principal

  a. O administrador entra no perfil de um usuário

  b. O administrador seleciona a opção "Denúncias"

  c. O administrador consegue visualizar todas as denúncias do usuário selecionado

  d. O caso de uso é encerrado

#### 2.11.2.2 Fluxo alternativos

 Este caso de uso não possui fluxos alternativos.

#### 2.11.2.3 Fluxo de exceção

 Este caso de uso não possui fluxos de exceção.

### 2.11.3 Regras de negócio

Este caso de uso não possui regras de negócio.

### 2.11.4 Condições prévias

* O usuário deve estar logado no sistema
* O usuário que se deseja ver as denúncias deve existir
* O usuário que deseja ver as denúncias de outro usuário deve ter permissão de administrador



### 2.12 Banir usuário 
#### 2.12.1 Breve descrição

Este caso de uso é destinado ao administrador que deseja banir um usuário do sistema com o objetivo de deixar o ambiente da aplicação saudável a todos os usuários.

### 2.12.2 Fluxo de eventos
#### 2.12.2.1 Fluxo principal

  a. O administrador entra no perfil de um usuário

  b. O administrador seleciona a opção "Banir este usuário"

  c. O sistema mostra uma mensagem de confirmação do banimento

  d. O usuário é banido do sistema

  e. O caso de uso é encerrado

#### 2.12.2.2 Fluxo alternativos

 Este caso de uso não possui fluxos alternativos.

#### 2.12.2.3 Fluxo de exceção

 Este caso de uso não possui fluxos de exceção.

### 2.12.3 Regras de negócio

Este caso de uso não possui regras de negócio.

### 2.12.4 Condições prévias

* O usuário deve estar logado no sistema
* O usuário que será banido deve existir
* O usuário que deseja banir outro usuário deve ter permissão de administrador
