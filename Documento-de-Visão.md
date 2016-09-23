# Documento de Visão

------------------------------------------------------------------------------------

| Data | Autor(es) | Versão | Descrição |
| :--: | :------: | :-----: | :-------: |
| 22/08/2016 | João Paulo, Vitor Barbosa, Victor Navarro e Jéssica Cristina | 1.0 | Versão Inicial do Documento |

------------------------------------------------------------------------------------

* [1. Introdução](#1-introdução)
* [2. Posicionamento](#2-posicionamento)
* [3. Descrição dos Envolvidos e dos Usuários](#3-descrição-dos-envolvidos-e-dos-usuários)
* [4. Visão Geral do Produto](#4-visão-geral-do-produto)
* [5. Recursos do Produto](#5-recursos-do-produto)
* [6. Restrições](#6-restrições)
* [7. Intervalos de Qualidade](#7-intervalos-de-qualidade)

------------------------------------------------------------------------------------

## 1. Introdução

### 1.1 Finalidade

A finalidade deste documento é de prover informações acerca do projeto que engloba a adoção e cadastro de animais de rua, de forma a reduzir o número de abandonos dos mesmos.

### 1.2 Escopo

Não é incomum deparar-se com animais abandonados nas ruas, muitas vezes machucados ou sofrendo mal tratos. O Audopt almeja o cadastro de tais animais em uma base de dados para facilitar o acesso de pessoas que desejam adotar.

### 1.3 Referências Bibliográficas

* VEJA. __O abandono de animais nas ruas virou um grave problema para a cidade__. Disponível em: <http://vejasp.abril.com.br/materia/animais-abandonados-cachorro-gato>. Acesso em 22 de agosto de 2016.
* Pet Imagem. __Animais abandonados é um problema social que precisa ser repensado__. Disponível em: <http://www.petimagem.com.br/animais-abandonados-e-um-problema-social-que-precisa-ser-repensado.aspx>. Acesso em 22 de agosto de 2016.

### 1.4 Visão Geral

Neste documento encontram-se diversas informações a respeito do software a ser implementado. A organização do documento é a seguinte: primeiramente, serão abordados as informações relacionadas ao posicionamento do software no mercado; em seguida serão apresentadas informações relacionadas aos envolvidos do sistema; e por último serão abordados os recursos do sistema a ser desenvolvido.

## 2. Posicionamento

### 2.1 Oportunidade de Negócios

O sistema de adoção de animais mostra-se muitas vezes cansativo e burocrático, ocasionando desistência de pessoas que querem ter algum animal domestico. O Audopt, ao ser voltada a animais de rua, busca facilitar o processo de adoção deles.

### 2.2 Descrição do Problema

| O problema seria | O abandono de animais nas ruas |
| :---------------: | :---------------------------: |
| que afeta | Estes animais abandonados |
| cujo impacto é | Um maior número de animais nas ruas sem um dono, fazendo estes ficarem sozinhos, aumentando também a probabilidade de atropelamentos destes animais nas estradas, ocasionando um maior índice de acidentes |
| e uma boa solução seria | Um sistema onde é possível, ao ver um animal de rua abandonado, tirar uma foto deste e cadastrá-lo (indicando sua localização em um mapa) para que outras pessoas possam encontrá-lo e adotá-lo. |

### 2.3 Sentença de Posição do Produto

| Para | cidadãos preocupados com o bem estar dos animais |
| :---: | :---------------------------------------------: |
| Que | desejam adotar animais de rua ou adotar animais que não podem mais ficar com seus donos |
| O | Audopt |
| Que | é uma aplicação _web_ |
| Diferente de | AdoteBicho, Adotacão e Adote um Focinho |
| Nosso Produto | tem como foco a interação entre pessoas preocupadas com o bem-estar de animais de rua ou de animais que perderão seus lares |

## 3. Descrição dos Envolvidos e dos Usuários

### 3.1 Resumo dos Envolvidos

| Nome | Descrição | Responsabilidade |
| :---: | :-------: | :--------------: |
| Equipe de Programação | Alunos da disciplina Desenho de Software, do curso de Engenharia de Software da Universidade de Brasília | Desenvolver e implementar o software seguindo os padrões ministrados na disciplina |

### 3.2 Resumo dos Usuários

| Nome | Descrição |
| :---: | :------: |
| Cidadãos | Pessoas preocupadas com o bem-estar da sua cidade e dos animais abandonados que desejam compartilhar a localização dos animais de rua para que outras pessoas possam adotá-los. |

### 3.3 Ambiente do Usuário
A aplicação será executada em navegadores e necessita de acesso à internet. Entre os navegadores, pode-se citar:
* Internet Explorer;
* Microsoft Edge;
* Google Chrome;
* Mozilla Firefox;
* Outros.

### 3.4 Perfis dos Envolvidos

#### 3.4.1 Equipe de Desenvolvimento

| Representantes | Jéssica Cristina de Oliveira (13/0142930), João Paulo Busche da Cruz (14/0023348), Victor Matias Navarro (14/0032932) e Vitor Barbosa de Araújo (14/0033149) |
| ------------ | --------------------------------------------------------------- |
| Descrição | Desenvolvedores |
| Tipo | Estudantes de Engenharia de Software, na disciplina de Desenho de Software. |
| Responsabilidades | Desenvolvimento e implementação da aplicação. |
| Critérios de Sucesso | Software implementado de acordo com a documentação. |
| Envolvimento | Alto |
| Comentários/Problemas | Aprendizado de uma nova forma de padronizar projetos de software. |

### 3.5 Principais Necessidades dos Usuários ou dos Envolvidos

| Necessidade | Prioridade | Preocupações | Solução Proposta | Solução Atual |
| :---------: | :--------: | :--------: | :--------------: | :-----------: |
| Reduzir o transtorno causado por animais de rua em cidades | Média | Um maior número de atropelamentos destes animais, ocasionando uma alta no índice de acidentes nas estradas | Cadastro destes animais para que pessoas interessadas neles possam adotá-los. | Recolhimento e sacrificação destes animais |
| Reduzir a possibilidade de transmissão de doenças por animais de rua | Alta | Aumento no número de doenças como raiva por ataques envolvendo animais de rua | Cadastro destes animais para que pessoas interessadas neles possam adotá-los. | Recolhimento e sacrificação destes animais |
| Reduzir o número de animais abandonados | Alta | Aumento na probabilidade de transmissão de doenças e de acidentes nas estradas | Cadastro destes animais para que pessoas interessadas neles possam adotá-los. |  Lares tradicionais e provisórios de animais abandonados |
| Doação de animal pela impossibilidade de cuidar deste | Alta | Abandoná-lo por falta de pessoas interessadas em adotá-lo | Cadastro destes animais para que pessoas interessadas neles possam adotá-los. | Entregar o animal para um casa de adoção |

## 3.6 Alternativas e Concorrência

* AdoteBicho

Site que  permite que o usuário se cadastre no sistema para que ele possa fazer parte da comunidade de adoção de animais. O site oferece a possibilidade de anunciar uma adoção, anunciar quando um animal foi encontrado ou perdido.

Disponível em: <http://www.adotebicho.com.br/artigos/45-adocao-animais/107-adotar-cao-gato>.

* Adotacão

Apesar do nome, o site permite que o usuário possa se cadastrar para adotar tanto um cachorro quanto um gato. O site disponibiliza imagens e informações dos animais, assim dando uma melhor visão para que o usuário possa adotar um animal com as características que estar procurando.

Disponível em: <http://www.adotacao.com.br/>

* Adote um focinho

O site é um sistema de adoção de cachorros, no qual ele disponibiliza os animais que estão para adoção, informações sobre eles e contatos para melhores informações de como proceder para a adoção.  

Disponível em: <http://www.adoteumfocinho.com.br/v1/#.V7rqELawe1E>

A diferenciação desse sistemas listados a cima e o Audopt, é que os sites que foram encontrados focam mais na adoção de cachorros e gatos, mas o  Audopt, tem o foco na adoção de qualquer tipo de animal que esteja abandonado e não 

## 4. Visão Geral do Produto

### 4.1 Perspectiva do Produto

Neste projeto, as informações sobre os animais abandonados serão transmitida pela forma de feeds, de forma que o usuário consiga ver mais facilmente os animais cadastrados no site.

O usuário irá interagir com o sistema cadastrando os animais de ruas, ou aqueles que o dono não consiga mais cuidar. O usuário poderá também marca os animais da aplicação caso tenha interesse nele ou ele já tenha sido adotado.

## 5. Recursos do Produto

* Cadastro de Animais de Rua: Neste recurso o usuário poderá cadastrar um animal de rua de sua cidade, contendo informações sobre este.

* Cadastro de Animais a ser Abandonado: Neste recurso o usuário poderá cadastrar um animal que ele não tenha mais condição de cuidar, para que este não seja abandonado nas ruas.

* Marcar Animais Interessados: Neste recurso o usuário poderá marcar um animal da aplicação, caso este esteja interessado em adotá-lo.

* Marcar Animais que foram Adotados: Neste recurso o usuário poderá marcar um animal da aplicação, caso esse animal já tenha sido adotado, para que o mesmo seja retirado da aplicação.

* Denunciar Maus Tratos aos Animais: Neste recurso o usuário poderá denunciar um usuário que cometa maus tratos a algum animal, para que este não possa mais adotar animais.

## 6. Restrições

* O usuário necessita de um serviço de internet para utilizar a aplicação;

* O usuário deve estar atento às normas reguladoras sobre animais feitas pelo IBAMA -- a aplicação não se responsabilizará por cadastro de animais proibidos.

## 7. Intervalos de Qualidade

### 7.1 Restrição de Implementação

A aplicação será implementada com a linguagem Ruby, utilizando o framework Rails.

### 7.2 Requisitos de Confiabilidade

Por se tratar de uma aplicação com foco em adoção de animais, é de extrema importância que as informações sobre os animais e pessoas que adotarão sejam precisas e corretas.

### 7.3 Requisitos de Privacidade

No cadastro da ferramenta, informações como endereço e telefone serão necessárias. Dessa forma, o usuário deve sentir-se seguro que tais informações não serão compartilhadas com nenhuma outra aplicação para nenhum outro fim.

### 7.4 Requisitos de Portabilidade

Sendo uma aplicação web, o sistema será portável ao ponto de poder ser utilizado em qualquer dispositivo eletrônico que disponha de um navegador.