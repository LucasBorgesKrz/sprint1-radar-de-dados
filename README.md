# Radar de Dados: Sprint 1

Primeira entrega da disciplina de Modelagem de Banco de Dados: levantamento de requisitos e modelo conceitual de uma plataforma de streaming de filmes e séries.

## Cenário

Usuários cadastrados assistem e avaliam filmes e séries, dando uma nota e um comentário para cada conteúdo.

## Entidades

| Entidade | Atributos |
|---|---|
| Usuario | email (PK), senha, data_nascimento |
| Conteudo | id_conteudo (PK), titulo, genero, tipo, duracao |
| Avaliacao | email_usuario (FK), id_conteudo (FK), data_avaliacao, nota, comentario |

Um usuário pode avaliar vários conteúdos, e um conteúdo pode ser avaliado por vários usuários. Por isso a relação é N:N, resolvida pela entidade Avaliacao.

O documento completo está em [Sprint TechX Dados LucasB.md](Sprint%20TechX%20Dados%20LucasB.md).

A continuação, com o modelo lógico e os scripts SQL, está no repositório [sprint2-modelo-logico](https://github.com/LucasBorgesKrz/sprint2-modelo-logico).
