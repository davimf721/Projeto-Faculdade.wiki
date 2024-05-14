# Exemplos de Código e Casos de Uso
Nesta seção, você encontrará exemplos de código e casos de uso para ajudá-lo a entender como usar o projeto de Cadastro de Ferramentas em diferentes situações.
## Exemplo de Cadastro de Ferramenta

```java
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
}
```
## Exemplo de Cadastro de Amigo
```java
public class AmigoDAO {
    private Connection conexao;

    public AmigoDAO(Connection conexao) {
        this.conexao = conexao;
    }

    public void inserir(Amigo amigo) throws SQLException {
        String sql = "INSERT INTO Amigos (id, nome, telefone) VALUES (?, ?, ?)";
        PreparedStatement stmt = conexao.prepareStatement(sql);
        stmt.setInt(1, amigo.getId());
        stmt.setString(2, amigo.getNome());
        stmt.setString(3, amigo.getTelefone());
        stmt.execute();
    }

    public List<Amigo> listar() throws SQLException {
        List<Amigo> amigos = new ArrayList<>();
        String sql = "SELECT * FROM Amigos";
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
```
## Caso de Uso: Registrar Empréstimo de Ferramenta
```java
Connection conexao = null;
try {
    // Estabelecer conexão com o banco de dados
    conexao = MySQLConnection.getConnection();

    // Criar uma instância de EmprestimoDAO
    EmprestimoDAO emprestimoDAO = new EmprestimoDAO(conexao);

    // Registrar empréstimo de uma ferramenta para um amigo
    Emprestimo emprestimo = new Emprestimo(1, 1, 1, new Date(), null, false);
    emprestimoDAO.registrarEmprestimo(emprestimo);

    // Verificar empréstimos ativos
    List<Emprestimo> emprestimosAtivos = emprestimoDAO.listarEmprestimosAtivos();
    for (Emprestimo emp : emprestimosAtivos) {
        System.out.println("Empréstimo ID: " + emp.getIdEmprestimo() + ", Ferramenta: " + emp.getIdFerramenta());
    } catch (SQLException e) {
    e.printStackTrace();
} finally {
    // Fechar a conexão com o banco de dados
    if (conexao != null) {
        try {
            conexao.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```