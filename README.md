📚 Literalura

Aplicação Java que consome a API pública do Gutendex (baseada no Project Gutenberg) para buscar livros por título, salvar no banco de dados e realizar consultas personalizadas.

🚀 Funcionalidades

🔎 Buscar livro pelo título (consumindo API externa)
💾 Salvar livro e autor no banco de dados
📚 Listar livros registrados
✍️ Listar autores registrados
📅 Listar autores vivos em determinado ano
🌍 Listar livros por idioma

🛠️ Tecnologias Utilizadas

- Java 17+
- Spring Boot
- Spring Data JPA
- Hibernate
- Banco de dados relacional (MySQL/PostgreSQL)
- API externa: Gutendex
- Maven

📦 Como Funciona a aplicação:

Recebe o título do livro pelo terminal
Consome a API Gutendex
Converte o JSON para objetos Java
Persiste Autor e Livro no banco
Permite consultas personalizadas via menu interativo

🧠 Estrutura do Projeto

Principal → Classe responsável pelo menu e fluxo da aplicação
Livro → Entidade JPA
Autor → Entidade JPA
LivroRepository → Interface JpaRepository para livros
AutorRepository → Interface JpaRepository para autores
ConsumoApi → Responsável por fazer requisições HTTP
ConverteDados → Responsável por converter JSON para objetos Java

🗄️ Consultas Personalizadas
📅 Buscar autores vivos em determinado ano

A consulta considera que o autor está vivo quando:

Ano de nascimento ≤ ano informado e não possui data de falecimento, ou faleceu após o ano informado

@Query("""
       SELECT a FROM Autor a
       WHERE a.dataNascimento <= :ano
       AND (a.dataFalecimento IS NULL OR a.dataFalecimento >= :ano)
       """)
List<Autor> autorVivoNoAno(@Param("ano") Integer ano);

🌍 Buscar livros por idioma

Permite buscar livros salvos nos idiomas:

es – Espanhol
en – Inglês
fr – Francês
pt – Português

▶️ Como Executar

Clone o repositório

git clone https://github.com/seu-usuario/literalura.git

Configure o application.properties com suas credenciais do banco:

spring.datasource.url=jdbc:mysql://localhost:3306/literalura
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
spring.jpa.hibernate.ddl-auto=update

Execute o projeto

mvn spring-boot:run
📌 Exemplo do Menu
1- buscar livro pelo título
2- listar livros registrados
3- listar autores registrados
4- listar autores vivos em um determinado ano
5- listar livros em um determinado idioma
0- sair
