```mermaid
---
title: Diagrama de Classes EletroShop
---

classDiagram
    class StatusProduto {
        <<enumeration>>
        A_VENDA,
        EM_OFERTA,
        VENDIDO
    }

    class Usuario {
        - String CPF
        - String nome
        - LocalDate dataNascimento
        - Localizacao local
        - String bio
        - String email
        - String password
        + Usuario(String nome, String dataNascimento, Localizacao local, String bio, String email, String password)
        + getNome(): String
        + setNome(String valor): void
        + getDataNascimento(): LocalDate
        + setDataNascimento(String valor): void
        + getLocalizacao(): Localizacao
        + setLocalizacao(Localizacao valor): void
    }

    class Produto {
        - UUID ID
        - String nome
        - double preco
        - Usuario detentor
        - String descricao
        - StatusProduto status
        + Produto(String nome, double preco, Usuario detentor, String descricao):void
        + getID(): UUID
        + setNome(String valor): void
        + getNome(): String
        + setPreco(double valor): void
        + getPreco(): double
        + setDetentor(Usuario valor): void
        + getDetentor(): Usuario
        + setDescricao(String valor): void
        + getDescricao(): String
        + getStatusProduto(): StatusProduto
        + setStatusProduto(StatusProduto valor): void
    }

    class Localizacao {
        - double latitude
        - double longitude
        + Localizacao(double latitude, double longitude)
        + getLatitude(): double
        + getLongitude(): double
        + toString(): string
    }

    class UsuarioDAO {
        <<interface>>
        + salvar(Usuario u): void
        + apagar(String CPF): void
        + atualizar(Usuario u): void
        + ler(String CPF): Usuario
        + lerTodosUsuarios(): HashMap<String, Usuario>
    }

    class UsuarioDAOImpl {
        - HashMap<String, Usuario> usuarios
        + salvar(Usuario u): void
        + apagar(String CPF): void
        + atualizar(Usuario u): void
        + ler(String CPF): Usuario
        + lerTodosUsuarios(): HashMap<String, Usuario>
    }

    class ProdutoDAO {
        <<interface>>
        + salvar(Produto p): void
        + apagar(Long ID): void
        + atualizar(Produto p): void
        + ler(Long ID): Usuario
        + lerTodosProdutos(): ArrayList<Produto>
    }

    class ProdutoDAOImpl {
        - ArrayList<Produto> produtos
        + save(Produto p): void
        + delete(Long ID): void
        + update(Produto p): void
        + read(Long ID): Usuario
        + lerTodosProdutos(): ArrayList<Produto>
    }
    
    class Carrinho {
        <<servico>>
        - UUID ID
        - Long IDUsuario
        - Produto[] produtos
        - double subTotal
    }

    UsuarioDAOImpl --|> UsuarioDAO : implements
    ProdutoDAOImpl --|> ProdutoDAO : implements
    Usuario "*" --> "1" Localizacao
    Usuario "1" --> "*" Produto
    Carrinho "1" --> "*" Produto
    Usuario "1" --> "1" Carrinho

    note "As implementações das interfaces de DAO \n serão Singletons até a \n integração com o Firebase"