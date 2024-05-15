# AmigoDAO.java
O `AmigoDAO` é uma classe responsável por lidar com operações de banco de dados relacionadas aos amigos em um sistema de cadastro de ferramentas.

## Estrutura do Código
A classe AmigoDAO possui os seguintes atributos e métodos:

### Atributos:

- `conexao`: Objeto de conexão com o banco de dados.
### Métodos:

- `inserir(Amigo amigo)`: Insere um novo amigo no banco de dados.
- `listar()`: Retorna uma lista de todos os amigos cadastrados.
- `buscar(int id)`: Busca um amigo pelo seu ID no banco de dados.
- `atualizar(Amigo amigo)`: Atualiza as informações de um amigo no banco de dados.
- `deletar(int id)`: Exclui um amigo do banco de dados com base no seu ID.

## Exemplo de Uso
A seguir, um exemplo de como usar a classe AmigoDAO para realizar operações de banco de dados:
```java
public class ExemploUso {
    public static void main(String[] args) {
        try (Connection conexao = MySQLConnection.getConnection()) {
            AmigoDAO amigoDAO = new AmigoDAO(conexao);

            // Criando um novo amigo
            Amigo novoAmigo = new Amigo("João", "123456789");

            // Inserindo o novo amigo no banco de dados
            amigoDAO.inserir(novoAmigo);
            System.out.println("Amigo adicionado com sucesso!");

            // Listando todos os amigos cadastrados
            List<Amigo> amigos = amigoDAO.listar();
            System.out.println("Lista de Amigos:");
            for (Amigo amigo : amigos) {
                System.out.println(amigo);
            }

            // Buscando um amigo pelo ID
            Amigo amigoBuscado = amigoDAO.buscar(1);
            System.out.println("Amigo encontrado: " + amigoBuscado);

            // Atualizando informações de um amigo
            amigoBuscado.setNome("João da Silva");
            amigoBuscado.setTelefone("987654321");
            amigoDAO.atualizar(amigoBuscado);
            System.out.println("Amigo atualizado com sucesso!");

            // Deletando um amigo pelo ID
            amigoDAO.deletar(1);
            System.out.println("Amigo deletado com sucesso!");
        } catch (SQLException e) {
            System.out.println("Erro ao conectar ao banco de dados: " + e.getMessage());
        }
    }
}
```
Lembre-se de substituir os valores de conexão com o banco de dados conforme sua configuração.

## Código completo
```java
package main.java.com.cadastroferramentas.dao;

import main.java.com.cadastroferramentas.model.Amigo;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;
public class AmigoDAO {
    private final Connection conexao;

    public AmigoDAO(Connection conexao) {
        this.conexao = conexao;
    }

    public void inserir(Amigo amigo) throws SQLException {
        String sql = "INSERT INTO amigos (nome, telefone) VALUES (?, ?)";
        PreparedStatement stmt = conexao.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
        stmt.setString(1, amigo.getNome());
        stmt.setString(2, amigo.getTelefone());
        stmt.execute();

        ResultSet rs = stmt.getGeneratedKeys();
        if (rs.next()) {
            amigo.setId(rs.getInt(1));
        }
    }

    public List<Amigo> listar() throws SQLException {
        List<Amigo> amigos = new ArrayList<>();
        String sql = "SELECT * FROM amigos";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();
        while (rs.next()) {
            int id = rs.getInt("id");
            String nome = rs.getString("nome");
            String telefone = rs.getString("telefone");
            Amigo amigo = new Amigo(id, nome, telefone);
            amigos.add(amigo);
        }
        return amigos;
    }

    public Amigo buscar(int id) throws SQLException {
        String sql = "SELECT * FROM amigos WHERE id = ?";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setInt(1, id);
        ResultSet rs = stmt.executeQuery();
        if (rs.next()) {
            String nome = rs.getString("nome");
            String telefone = rs.getString("telefone");
            return new Amigo(id, nome, telefone);
        } else {
            return null;
        }
    }

    public void atualizar(Amigo amigo) throws SQLException {
        String sql = "UPDATE amigos SET nome = ?, telefone = ? WHERE id = ?";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setString(1, amigo.getNome());
        stmt.setString(2, amigo.getTelefone());
        stmt.setInt(3, amigo.getId());
        stmt.execute();
    }

    public void deletar(int id) throws SQLException {
        String sql = "DELETE FROM amigos WHERE id = ?";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setInt(1, id);
        stmt.execute();
    }
}
```