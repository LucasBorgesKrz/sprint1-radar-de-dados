Disciplina: Modelagem de Banco de Dados
Aluno: Lucas Borges Krziminski

Cenario Escolhido: 

Streaming de filmes e séries

A plataforma de streaming tem usuários cadastrados. Cada usuário pode assistir e avaliar vários filmes e séries, dando uma nota e um comentário sobre o conteúdo assistido.

Entidades e Atributos:

Usuario: 

- email (PK)
- senha
- data_nascimento

Conteudo:(Filmes/Series)

- id_conteudo (PK)
- titulo
- genero
- tipo (filme ou série)
- duracao

 Avaliacao: 

- email_usuario (FK - Usuário)
- id_conteudo (FK - Conteúdo)
- data_avaliacao
- nota
- comentario

Relacionamentos: 

Usuário avalia Conteúdo

Cardinalidade: N:N

Um usuário pode avaliar vários conteúdos diferentes, e um mesmo conteúdo pode ser avaliado por vários usuários. Por isso o relacionamento é N:N.