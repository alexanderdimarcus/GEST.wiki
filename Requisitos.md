Abaixo estão listadas as funcionalidades planejadas para o desenvolvimento do sistema.

**Planejamento do projeto**

* ~Criação do repositório no GitHub.~

* ~Definição da linguagem e suas tecnologias.~

* ~Definição final do que vai ser o sistema.~

* ~Escrita e organização das histórias no backlog.~
***



**Interface, infraestrutura e acesso**

* Como usuário, quero uma tela inicial gráfica com menus de navegação claros, para acessar facilmente as funcionalidades de estoque, vendas e relatórios sem fechar a aplicação.

* Como desenvolvedor, quero fazer a conexão com o banco de dados PostgreSQL, para garantir que os dados do sistema sejam salvos de forma persistente e segura.

* Como administrador, quero uma tela de autenticação para o sistema, para impedir que usuários não autorizados acessem ou modifiquem dados sensíveis.

* Como administrador, quero que o sistema registre no banco quem realizou cada alteração importante, para ter rastreabilidade e controle sobre as ações dos usuários.

***


**Gestão de cadastros**

* Como gerente, quero um formulário gráfico para cadastrar fornecedores, para manter um registro organizado.

* Como gerente, quero ver uma lista com todos os fornecedores e seus contatos, para facilitar a comunicação e consulta de dados quando necessário.

* Como estoquista, quero uma tela para cadastrar novos produtos, para inserir novos itens no catálogo do sistema.

* Como estoquista, quero uma tela que adapte os campos visíveis (ex: mostrar "Validade" apenas para Perecíveis), para preencher apenas as informações relevantes para cada tipo de produto.

***

**Operações de estoque e vendas**

* Como estoquista, quero ver uma tabela com todos os produtos cadastrados, para conferir rapidamente o inventário disponível e suas características.

* Como vendedor, quero uma tela para buscar um produto e lançar saídas, para atualizar o saldo do estoque em tempo real conforme as vendas acontecem.

* Como estoquista, quero lançar a entrada de múltiplos itens de uma só vez na mesma operação, para agilizar o processo de reposição.

***

**Relatórios e gestão do negócio**

* Como dono da loja, quero uma tela inicial com "cards" mostrando a saúde do negócio (por exemplo: total de produtos, valor em estoque), para ter uma visão rápida e resumida dos indicadores principais.

* Como estoquista, quero visualizar um destaque visual (ex: cor vermelha) para produtos em situação crítica (estoque baixo ou vencimento próximo), para priorizar a reposição ou promoção desses itens.

* Como gerente, quero exportar a lista de produtos para um arquivo externo (por exemplo: .csv), para realizar conferências físicas no estoque ou enviar relatórios por e-mail.

***

**Requisitos Não-Funcionais, restrições técnicas e padrões adotados no projeto:**

* **Linguagem (Backend):** Java.

* **Interface Gráfica (Frontend):** JavaFX.

* **Banco de Dados:** PostgreSQL.

* **Persistência:** JDBC com padrão DAO (Data Access Object).

* **Gerenciamento de Dependências:** Maven.

* **Sistema Operacional:** Multiplataforma (Windows/Linux/MacOS) via JVM.
***
