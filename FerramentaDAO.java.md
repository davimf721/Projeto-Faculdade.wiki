# FerramentaDAO.java
A classe `FerramentaDAO` é responsável por interagir com o banco de dados para realizar operações relacionadas às ferramentas, como inserção, listagem, busca, atualização e exclusão.
## Atributos
- `conexao`: Objeto do tipo `Connection` que representa a conexão com o banco de dados.

## Construtor
- `FerramentaDAO(Connection conexao)`: Construtor que recebe uma conexão com o banco de dados e a associa ao atributo `conexao` da classe.

## Métodos
- `inserir(Ferramenta ferramenta) throws SQLException`: Insere uma nova ferramenta no banco de dados.

- `listar() throws SQLException`: Lista todas as ferramentas cadastradas no banco de dados.

- `buscar(int id) throws SQLException`: Busca uma ferramenta pelo seu identificador único.

- `atualizar(Ferramenta ferramenta) throws SQLException`: Atualiza os dados de uma ferramenta no banco de dados.

- `deletar(int id) throws SQLException`: Deleta uma ferramenta do banco de dados com base no seu identificador único.

## Detalhes dos Métodos
- O método `inserir` prepara uma instrução SQL de inserção com os dados da ferramenta e a executa no banco de dados.

- O método `listar` executa uma consulta SQL para selecionar todas as ferramentas cadastradas, itera sobre o resultado e cria objetos `Ferramenta` com os dados recuperados.

- O método `buscar` executa uma consulta SQL para selecionar uma ferramenta com base no seu identificador único e retorna um objeto `Ferramenta` com os dados recuperados, ou `null` se a ferramenta não for encontrada.

- O método `atualizar` prepara uma instrução SQL de atualização com os novos dados da ferramenta e a executa no banco de dados.

- O método `deletar` prepara uma instrução SQL de exclusão com base no identificador único da ferramenta e a executa no banco de dados.

## Exceções
Todos os métodos lançam uma SQLException em caso de falha na execução da operação no banco de dados.

Esta é uma visão geral da classe FerramentaDAO e seus métodos. Ela fornece uma interface para realizar operações de CRUD (Create, Read, Update, Delete) em ferramentas no banco de dados.

## Código completo

```java
package main.java.com.cadastroferramentas.dao;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class FerramentaDAO {
    private Connection conexao;

    public FerramentaDAO(Connection conexao) {
        this.conexao = conexao;
    }

    public void inserir(Ferramenta ferramenta) throws SQLException {
        String sql = "INSERT INTO Ferramentas (id, nome, marca, custoAquisicao) VALUES (?, ?, ?, ?)";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setInt(1, ferramenta.getId());
        stmt.setString(2, ferramenta.getNome());
        stmt.setString(3, ferramenta.getMarca());
        stmt.setDouble(4, ferramenta.getCustoAquisicao());
        stmt.execute();
    }

    public List<Ferramenta> listar() throws SQLException {
        List<Ferramenta> ferramentas = new ArrayList<>();
        String sql = "SELECT * FROM Ferramentas";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();
        while (rs.next()) {
            int id = rs.getInt("id");
            String nome = rs.getString("nome");
            String marca = rs.getString("marca");
            double custoAquisicao = rs.getDouble("custoAquisicao");
            Ferramenta ferramenta = new Ferramenta(id, nome, marca, custoAquisicao);
            ferramentas.add(ferramenta);
        }
        return ferramentas;
    }

    public Ferramenta buscar(int id) throws SQLException {
        String sql = "SELECT * FROM Ferramentas WHERE id = ?";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setInt(1, id);
        ResultSet rs = stmt.executeQuery();
        if (rs.next()) {
            String nome = rs.getString("nome");
            String marca = rs.getString("marca");
            double custoAquisicao = rs.getDouble("custoAquisicao");
            return new Ferramenta(id, nome, marca, custoAquisicao);
        } else {
            return null;
        }
    }

    public void atualizar(Ferramenta ferramenta) throws SQLException {
        String sql = "UPDATE Ferramentas SET nome = ?, marca = ?, custoAquisicao = ? WHERE id = ?";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setString(1, ferramenta.getNome());
        stmt.setString(2, ferramenta.getMarca());
        stmt.setDouble(3, ferramenta.getCustoAquisicao());
        stmt.setInt(4, ferramenta.getId());
        stmt.execute();
    }

    public void deletar(int id) throws SQLException {
        String sql = "DELETE FROM Ferramentas WHERE id = ?";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setInt(1, id);
        stmt.execute();
    }

}
```
