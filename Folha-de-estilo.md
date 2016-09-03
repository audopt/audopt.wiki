# Folha de estilo

Neste documento serão apresentadas as recomendações de escrita de código para o projeto __Audopt__ sobre os seguintes tópicos:

* [1. Estilo de código](#1-coding-style)
* [2. Comentários](#2-comments)
* [3. Nomes](#3-naming)
* [4. Coleções](#4-collections)
* _[5. Strings](#5-strings)_
* _[6. Hashes](#6-hashes)_
* [7. Argumentos e variáveis](#7-keyword-arguments-and-variables)
* [8. Referências](#8-references)

## 1. Estilo de código
* Usar dois espaços de indentação
* Não deixar espaços em branco no fim da linha
* Linhas não terão mais que 80 caracteres
* Devvem haver espaços antes e depois de operadores, dois pontos, vírgulas, `=`, `{`, `?` and `}`

         @missing_medals = @medals - current_user.medals
         @answers.map { |x, y| x.right_answer == y }
         if !current_user.accepted_questions.include? (q.id)
         before_action :verify_user_permission, only: [:destroy, :edit]


* Não devem haver espaços depois de `!`, `(`, `)`, `[`, `]`

         !current_user.nil?
         def battle_answer_notification(battle, answer)
         [a, b, c].each

* Deve haver uma linha em branco em dois métodos

         def new_battle_notification(battle)
           ...
         end
         
         def first_notification
           ...
         end

* Em métodos, `return` não será usado

         # não será usado
         def logged_in?
           return !current_user.nil?
         end

         # será usado
         def logged_in?
           !current_user.nil?
         end


* O operador `||=` será usado para inicializar variáveis

         @current_user ||= User.find_by(id: session[:user_id])

* Laços `For` não serão usados, a não ser que haja uma boa razão para isto
* `Then` não será usado em `if` ou `unless`
* Usar `&&` e `||` ao invés de `and` and `or`. Além disso, usar `!` ao invés de `not`
* Todo `if` deve ter um `else`. Se a condição do `else` não faz nada, deve haver um comentário dizendo que não há nada a ser feito.

         if i == 1
           check_permission = true
         else
           # nothing to do
         end

* Parênteses não serão utilizados em `if` ou `else`, a não ser que a situação demande o uso de `&&` or `||`.

         # parênteses não usados
         if @battle.save
         
         # parênteses usados
         if(user && user.authenticate(params[:session][:password]))

## 2. Comentários 
* Todo comentário deve começar com um `#` e um espaço

         # this is a comment

* Comentários com mais de uma linha devem começar com um `#` e um espaço em cada linha

         # comment in multiple lines
         # another line

## 3. Nomes
* Variáveis e métodos devem ser escritos em `snake case`

         auxiliar_exam = push_questions_auxiliar(questions)

* Nomes de classe devem ser escritos em `camel case`

         class ExamsController

* Constantes devem começar com 'screaming snake case'

         ALTERNATIVES_COUNT = 5

* Métodos _singleton_ devem ser escritos como `self.method`, não `class_name.method`

         # errado
         class Battle < ActiveRecord::Base
             def all_played?
                Battle.player_1_start and Battle.player_2_start
             end         
         end

         # correto
         class Battle < ActiveRecord::Base
           def all_played?
             self.player_1_start && self.player_2_start
           end
         end

* Variáveis de classes (variáveis que começam com `@@`) devem ser evitadas
* Métodos públicos, privados e protegidos devem ser indentados com dois espaços depois de suas definições
        
      private

        def comment_params
          params.require(:comment).permit(:content)
        end


## 4. Coleções
* Vetores devem ser escritos deixando um espaço entre o primeiro colchete e um espaço antes do segundo colchete.

         battle.player_1_answers = [ '.', '.', '.', '.', '.', '.', '.', '.', '.', '.' ]

* Declarações de `hash` devem ser escritas deixando um espaço depois da primeira chave e um espaço antes da segunda chave.

         post :create, user: { nickname: 'newuser', name: 'New User', email: 'newuser@email.com', password: '12345678', password_confirmation: '12345678' }

## 5. Strings
* Interpolação será usada ao invés de concatenação

         flash[:danger] = "Não há questões cadastradas do ano de #{params[:year_exam]}."

* Aspas simples serão usadas para definir strings, a não ser que a string contenha interpolação

         flash[:danger] = "Você deve responder uma prova antes para obter seu resultado."

## 6. Hashes
* Usar a sintaxe JSON para literais Hash. Por exemplo:
   
           
         def method_missing method_name, *args
           method_name = method_name.to_s
           if method_name.slice! /_questions/
           cmp_hash = { "beginner" => lambda { |hit_rate| hit_rate >= 75.0 },
                        "intermediate" => lambda { |hit_rate| hit_rate >= 30.0 && hit_rate < 75.0 },
                        "advanced" => lambda { |hit_rate| hit_rate < 30.0 }
                      }
         end
        
## 7. Argumentos e variáveis

* Nomes de variáveis serão escritos sem abreviações e separados por `_`.

         file_content = uploaded_file.read

## 8. Referências

* __https://github.com/styleguide/ruby__
* __https://github.com/marceloabk/tecProgRunner/wiki/Style-Sheet__
