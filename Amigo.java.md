# Amigo.java

O modelo `Amigo` é responsável por representar um amigo e seus atributos no sistema de cadastro de ferramentas. Ele fornece métodos para acessar e modificar os atributos de um amigo, além de uma representação textual para exibição.
## Atributos do Amigo
A classe Amigo possui os seguintes atributos:

- `id`: Identificador único do amigo.
- `nome`: Nome do amigo.
- `telefone`: Número de telefone do amigo.

## Construtores
A classe Amigo possui dois construtores:

- `Amigo(String nome, String telefone)`: Construtor para criar uma nova instância de Amigo com os atributos nome e telefone especificados.
- `Amigo(int id, String nome, String telefone)`: Construtor para criar uma nova instância de Amigo com todos os atributos especificados, incluindo o identificador único.

## Métodos Getters e Setters
A classe Amigo possui métodos getters e setters para acessar e modificar os atributos do amigo:

- `getId(): int`: Retorna o identificador único do amigo.
- `setId(int id): void`: Define o identificador único do amigo.
- `getNome(): String`: Retorna o nome do amigo.
- `setNome(String nome)`: void: Define o nome do amigo.
- `getTelefone()`: String: Retorna o número de telefone do amigo.
- `setTelefone(String telefone): void`: Define o número de telefone do amigo.

## Método toString()
A classe `Amigo` sobrescreve o método `toString()` para fornecer uma representação textual do amigo. Este método retorna uma string formatada contendo informações sobre o amigo, incluindo seu identificador, nome e número de telefone.

Esta é uma visão geral das funcionalidades do modelo `Amigo.java`. Ele fornece uma estrutura para representar e manipular informações sobre amigos no sistema de cadastro de ferramentas.

## Código completo 
```java
package main.java.com.cadastroferramentas.model;

public class Amigo {
    private int id;
    private String nome;
    private String telefone;

    public Amigo(String nome, String telefone)  {
        this.nome = nome;
        this.telefone = telefone;
    }

    public Amigo(int id, String nome, String telefone) {
        this.id = id;
        this.nome = nome;
        this.telefone = telefone;
    }

    public int getId() {
        return id;
    }
    public void  setId(int id){
        this.id  = id;
    }

    public String  getNome() {
        return nome;
    }
    public void setNome(String nome) {
        this.nome = nome;
    }
    public String getTelefone() {
        return telefone;
    }

    public void setTelefone(String telefone) {
        this.telefone = telefone;
    }
    @Override
    public String toString() {
        return "ID: " + id + ", Nome: " + nome + ", Telefone: " + telefone;
    }
}
```
