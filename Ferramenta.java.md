# Ferramenta.java
O modelo Ferramenta é responsável por representar uma ferramenta e seus atributos no sistema de cadastro de ferramentas. Ele fornece métodos para acessar e modificar os atributos de uma ferramenta, além de uma representação textual para exibição.
## Atributos da Ferramenta
A classe `Ferramenta` possui os seguintes atributos:

- `id`: Identificador único da ferramenta.
- `nome`: Nome da ferramenta.
- `marca`: Marca da ferramenta.
- `custoAquisicao`: Custo de aquisição da ferramenta.

## Construtores
A classe Ferramenta possui dois construtores:

- `Ferramenta(String nome, String marca, double custoAquisicao)`: Construtor para criar uma nova instância de Ferramenta com os atributos nome, marca e custo de aquisição especificados.
- `Ferramenta(int id, String nome, String marca, double custoAquisicao)`: Construtor para criar uma nova instância de Ferramenta com todos os atributos especificados, incluindo o identificador único.

## Métodos Getters e Setters
A classe Ferramenta possui métodos getters e setters para acessar e modificar os atributos da ferramenta:

- `getId()`: int: Retorna o identificador único da ferramenta.
- `setId(int id)`: void: Define o identificador único da ferramenta.
- `getNome()`: String: Retorna o nome da ferramenta.
- `setNome(String nome)`: void: Define o nome da ferramenta.
- `getMarca()`: String: Retorna a marca da ferramenta.
- `setMarca(String marca)`: void: Define a marca da ferramenta.
- `getCustoAquisicao()`: double: Retorna o custo de aquisição da ferramenta.
- `setCustoAquisicao(double custoAquisicao)`: void: Define o custo de aquisição da ferramenta.

## Método toString()
A classe `Ferramenta` sobrescreve o método `toString()` para fornecer uma representação textual da ferramenta. Este método retorna uma string formatada contendo informações sobre a ferramenta, incluindo seu identificador, nome, marca e custo de aquisição.

Esta é uma visão geral das funcionalidades do modelo `Ferramenta.java`. Ele fornece uma estrutura para representar e manipular informações sobre ferramentas no sistema de cadastro de ferramentas.

## codigo completo:
```java
package main.java.com.cadastroferramentas.model;

public class Ferramenta {
    private  int id;
    private String nome;
    private String marca;
    private double custoAquisicao;

    public Ferramenta(String nome, String marca, double custoAquisicao) {
        this.nome = nome;
        this.marca = marca;
        this.custoAquisicao = custoAquisicao;
    }

    public Ferramenta(int id, String nome, String marca, double custoAquisicao) {
        this.id = id;
        this.nome = nome;
        this.marca = marca;
        this.custoAquisicao = custoAquisicao;
    }

    public int getId() {
        return id;
    }
    public void setId(int id) {
        this.id = id;
    }
    public String getNome() {
        return nome;
    }
    public void setNome(String nome) {
        this.nome = nome;
    }
    public String getMarca() {
        return marca;
    }
    public void setMarca(String marca) {
        this.marca = marca;
    }
    public double getCustoAquisicao() {
        return custoAquisicao;
    }
    public void setCustoAquisicao(double custoAquisicao) {
        this.custoAquisicao = custoAquisicao;
    }
    // Sobrescrevendo o método toString para exibir informações da ferramenta
    @Override
    public String toString() {
        return "ID: " + id + ", Nome: " + nome + ", Marca: " + marca + ", Custo de Aquisição: R$ " + custoAquisicao;
    }
}
```