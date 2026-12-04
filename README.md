# APS - T01

Grupo: Breno Haese, Nycolas Monjardim, Paulo Amorim

Esse é o trabalho final da disciplina de APS (Análise e Projeto de Sistemas).
O trabalho consiste em um sistema de uma escola de cursos de informática que
permite o cadastro de cursos, turmas, professores, alunos e matrículas.
O objetivo é implementar a arquitetura MVC (Model, View, Control), que busca
separar a lógica de negócios, da interface de usuário, das classes do domínio
do problema, e da persistência, fornecendo ao projeto uma melhor organização de código.

## Design Patterns

| Pattern | Onde aparece | Papel no projeto |
|---|---|---|
| MVC | `views`, `controls`, `models` | As views encaminham as ações ao `Control`; os controllers acionam os services e atualizam a interface |
| Dependency Injection (via construtor) | Controllers, services e views | Cada objeto recebe suas dependências de fora, como `AlunoService(AlunoDAO dao)` |
| Factory (static factory methods) | `ControlFactory`, `ServiceFactory`, `DAOFactory` | Centraliza a criação e a ligação dos objetos |
| DAO | `DAO<T, K>` e subclasses | Isola o acesso ao banco via Hibernate em uma classe genérica |
| Facade | `Control` | Oferece às views um ponto de entrada único e delega aos controllers específicos |

As factories são classes com métodos estáticos de criação; não implementam os patterns Factory Method ou Abstract Factory do catálogo GoF. Os services implementam interfaces (`IAlunoService` etc.), mas os controllers dependem das classes concretas.

### Referências

- Gamma, E.; Helm, R.; Johnson, R.; Vlissides, J. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
- Fowler, M. [Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html).
- Alur, D.; Crupi, J.; Malks, D. *Core J2EE Patterns*. 2. ed. Prentice Hall, 2003.

## Tecnologias

- Java (nível de compilação 16) e Swing, com telas criadas no GUI Designer do IntelliJ
- Hibernate 5.6
- PostgreSQL
- Maven

## Configuração do banco

A conexão está em `src/main/resources/hibernate.cfg.xml`:

| Propriedade | Valor padrão |
|---|---|
| URL | `jdbc:postgresql://localhost:5432/meu_exemplo` |
| Usuário | `postgres` |
| Senha | `postgre` |

Crie o banco antes de executar:

```bash
createdb -h localhost -U postgres meu_exemplo
```

As tabelas são criadas ou atualizadas pelo Hibernate (`hbm2ddl.auto=update`). Ajuste as credenciais conforme sua instalação.

## Execução

Requer JDK 16 ou superior e um ambiente gráfico.

```bash
mvn compile exec:java -Dexec.mainClass=controls.Control
```

Como alternativa, importe o `pom.xml` no IntelliJ IDEA e execute a classe `controls.Control`.

## Principais regras

- Não é possível excluir um aluno com matrículas, nem um curso ou professor com turmas.
- A sigla de um curso é única e tem no máximo 5 caracteres.
- Uma turma nova não pode começar no passado, deve terminar depois do início e ter limite de vagas positivo.
- Matrículas só são criadas em turmas com matrículas abertas; a data não pode ser futura nem posterior ao início da turma.
- Notas vão de 0 a 10; a partir de 6 o aluno é aprovado.
- Uma turma só pode ser excluída se estiver fechada e sem matrículas.

## Estrutura

| Pacote (`src/main/java/`) | Responsabilidade |
|---|---|
| `models` | Entidades, enums, conversores e formatação |
| `views` | Interface Swing |
| `controls` | Intermediação entre views e services |
| `services` | Regras de negócio |
| `datasources` | Persistência (DAOs) |
