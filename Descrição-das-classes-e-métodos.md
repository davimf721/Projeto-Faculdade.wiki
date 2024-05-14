# Descrição das Classes e Métodos
Nesta seção, você encontrará uma descrição detalhada das principais classes e métodos do projeto de Cadastro de Ferramentas.

## Ferramenta
A classe Ferramenta representa uma ferramenta e seus atributos. Esta classe possui os seguintes métodos:

- Ferramenta(nome: String, marca: String, custoAquisicao: double): Construtor para criar uma nova instância de Ferramenta com os atributos especificados.
- getNome(): String: Retorna o nome da ferramenta.
- setNome(nome: String): void: Define o nome da ferramenta.
- getMarca(): String: Retorna a marca da ferramenta.
- setMarca(marca: String): void: Define a marca da ferramenta.
- getCustoAquisicao(): double: Retorna o custo de aquisição da ferramenta.
- setCustoAquisicao(custoAquisicao: double): void: Define o custo de aquisição da ferramenta.
## Amigo
A classe Amigo representa um amigo e seus atributos. Esta classe possui os seguintes métodos:

- Amigo(nome: String, telefone: String): Construtor para criar uma nova instância de Amigo com os atributos especificados.
- getNome(): String: Retorna o nome do amigo.
- setNome(nome: String): void: Define o nome do amigo.
- getTelefone(): String: Retorna o telefone do amigo.
- setTelefone(telefone: String): void: Define o telefone do amigo.
## Emprestimo
A classe Emprestimo representa um empréstimo de ferramenta e seus atributos. Esta classe possui os seguintes métodos:

- Emprestimo(idEmprestimo: int, idFerramenta: int, idAmigo: int, dataEmprestimo: Date, dataDevolucao: Date, devolvido: boolean): Construtor para criar uma nova instância de Emprestimo com os atributos especificados.
- getIdEmprestimo(): int: Retorna o ID do empréstimo.
- setIdEmprestimo(idEmprestimo: int): void: Define o ID do empréstimo.
- getIdFerramenta(): int: Retorna o ID da ferramenta emprestada.
- setIdFerramenta(idFerramenta: int): void: Define o ID da ferramenta emprestada.
- getIdAmigo(): int: Retorna o ID do amigo que realizou o empréstimo.
- setIdAmigo(idAmigo: int): void: Define o ID do amigo que realizou o empréstimo.
- getDataEmprestimo(): Date: Retorna a data de empréstimo.
- setDataEmprestimo(dataEmprestimo: Date): void: Define a data de empréstimo.
- getDataDevolucao(): Date: Retorna a data de devolução.
- setDataDevolucao(dataDevolucao: Date): void: Define a data de devolução.
- isDevolvido(): boolean: Verifica se o empréstimo foi devolvido.
- setDevolvido(devolvido: boolean): void: Define se o empréstimo foi devolvido.