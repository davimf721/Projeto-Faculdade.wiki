# Emprestimo.java
`Emprestimo.java` é uma classe modelo que representa um empréstimo de uma ferramenta a um amigo. A classe contém atributos e métodos para gerenciar as informações relacionadas a um empréstimo, incluindo a identificação do empréstimo, da ferramenta, do amigo, as datas de empréstimo e devolução, e o status de devolução.

## Estrutura da Classe
```java
package main.java.com.cadastroferramentas.model;

import java.sql.Date;

public class Emprestimo {
    private int idEmprestimo;
    private int idFerramenta;
    private int idAmigo;
    private Date dataEmprestimo;
    private Date dataDevolucao;
    private boolean devolvido;

    public Emprestimo(int idEmprestimo, int idFerramenta, int idAmigo, Date dataEmprestimo, Date dataDevolucao, boolean devolvido) {
        this.idEmprestimo = idEmprestimo;
        this.idFerramenta = idFerramenta;
        this.idAmigo = idAmigo;
        this.dataEmprestimo = dataEmprestimo;
        this.dataDevolucao = dataDevolucao;
        this.devolvido = devolvido;
    }

    public int getIdEmprestimo() {
        return idEmprestimo;
    }

    public void setIdEmprestimo(int idEmprestimo) {
        this.idEmprestimo = idEmprestimo;
    }

    public int getIdFerramenta() {
        return idFerramenta;
    }

    public void setIdFerramenta(int idFerramenta) {
        this.idFerramenta = idFerramenta;
    }

    public int getIdAmigo() {
        return idAmigo;
    }

    public void setIdAmigo(int idAmigo) {
        this.idAmigo = idAmigo;
    }

    public Date getDataEmprestimo() {
        return dataEmprestimo;
    }

    public void setDataEmprestimo(Date dataEmprestimo) {
        this.dataEmprestimo = dataEmprestimo;
    }

    public Date getDataDevolucao() {
        return dataDevolucao;
    }

    public void setDataDevolucao(Date dataDevolucao) {
        this.dataDevolucao = dataDevolucao;
    }

    public boolean isDevolvido() {
        return devolvido;
    }

    public void setDevolvido(boolean devolvido) {
        this.devolvido = devolvido;
    }

    @Override
    public String toString() {
        return "ID Empréstimo: " + idEmprestimo + ", ID Ferramenta: " + idFerramenta + ", ID Amigo: " + idAmigo +
                ", Data Empréstimo: " + dataEmprestimo + ", Data Devolução: " + dataDevolucao + ", Devolvido: " + devolvido;
    }
}
```

## Atributos
- `int idEmprestimo`: Identificador único do empréstimo.
- `int idFerramenta`: Identificador da ferramenta emprestada.
- `int idAmigo`: Identificador do amigo que pegou emprestada a ferramenta.
- `Date dataEmprestimo`: Data em que o empréstimo foi realizado.
- `Date dataDevolucao`: Data prevista para a devolução da ferramenta.
- `boolean devolvido`: Status de devolução, indicando se a ferramenta foi devolvida.

## Construtor 
```java
public Emprestimo(int idEmprestimo, int idFerramenta, int idAmigo, Date dataEmprestimo, Date dataDevolucao, boolean devolvido) {
    this.idEmprestimo = idEmprestimo;
    this.idFerramenta = idFerramenta;
    this.idAmigo = idAmigo;
    this.dataEmprestimo = dataEmprestimo;
    this.dataDevolucao = dataDevolucao;
    this.devolvido = devolvido;
}
```

## Métodos
- `getIdEmprestimo()` e `setIdEmprestimo(int idEmprestimo)`: Obtém e define o identificador do empréstimo.
- `getIdFerramenta()` e `setIdFerramenta(int idFerramenta)`: Obtém e define o identificador da ferramenta.
- `getIdAmigo()` e `setIdAmigo(int idAmigo)`: Obtém e define o identificador do amigo.
- `getDataEmprestimo()` e `setDataEmprestimo(Date dataEmprestimo)`: Obtém e define a data do empréstimo.
- `getDataDevolucao()` e `setDataDevolucao(Date dataDevolucao)`: Obtém e define a data de devolução.
- `isDevolvido()` e `setDevolvido(boolean devolvido)`: Obtém e define o status de devolução.
- `toString()`: Retorna uma representação em string dos dados do empréstimo.

## Exemplo de Uso
Aqui está um `exemplo` de como criar um objeto Emprestimo e utilizar seus métodos:

```java 
import java.sql.Date;

public class Main {
    public static void main(String[] args) {
        Date dataEmprestimo = Date.valueOf("2023-05-01");
        Date dataDevolucao = Date.valueOf("2023-05-15");
        
        Emprestimo emprestimo = new Emprestimo(1, 101, 202, dataEmprestimo, dataDevolucao, false);
        
        System.out.println(emprestimo);
        
        emprestimo.setDevolvido(true);
        System.out.println("Status de devolução atualizado: " + emprestimo.isDevolvido());
    }
}
```

## Conclusão
A classe `Emprestimo` é essencial para gerenciar as informações de empréstimos de ferramentas no sistema. Ela encapsula todos os detalhes necessários e fornece métodos para manipular esses dados de forma eficiente.