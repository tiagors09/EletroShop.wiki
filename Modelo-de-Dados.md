```mermaid
---
title: Diagrama de Classes EletroShop
---

classDiagram
    class Localizacao {
        - double latitude
        - double longitude
        + Localizacao(double latitude, double longitude)
        + toString(): string
    }

    class Usuario {
        - Long ID
        - String nome
        - Date dataNascimento
        - Localizacao local
        - String bio
        - String email
        - String password
        + Usuario(String nome, Date dataNascimento, Localizacao local, String bio, String email, String password): void
        + getNome(): String
        + setNome(String valor): void
        + getDataNascimento(): Date
        + setDataNascimento(Date valor): void
        + getLocalizacao(): Localizacao
        + setLocalizacao(Localizacao valor): void
    }

    class Produto {
        - Long ID
        - String nome
        - double preco
        - Usuario detentor
        - String descricao
        + Produto(String nome, double preco, Usuario detentor, String descricao): void
        + setNome(String valor): void
        + getNome(): String
    }

    class UsuarioDAO {
        <<interface>>
        + save(Usuario u): void
        + delete(Long ID): void
        + update(Usuario u): void
        + read(Long ID): Usuario
    }

    class UsuarioDAOImpl {
        + save(Usuario u): void
        + delete(Long ID): void
        + update(Usuario u): void
        + read(Long ID): Usuario
    }

    class ProdutoDAO {
        <<interface>>
        + save(Produto p): void
        + delete(Long ID): void
        + update(Produto p): void
        + read(Long ID): Usuario
    }

    class ProdutoDAOImpl {
        + save(Produto p): void
        + delete(Long ID): void
        + update(Produto p): void
        + read(Long ID): Usuario
    }

    class Carrinho {
        <<Service>>
        - Long ID
        - Produto[] produtos
    }

    UsuarioDAOImpl --|> UsuarioDAO : implements
    ProdutoDAOImpl --|> ProdutoDAO : implements
    Usuario "*" --> "1" Localizacao
    Carrinho "1" --> "*" Produto
    Usuario "1" --> "1" Carrinho
