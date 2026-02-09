## Requisitos

Esta seção apresenta os requisitos funcionais e não-funcionais do sistema.

### Histórias do Projeto

**História 1 — Configuração do banco de dados (PostgreSQL)**  
*Como desenvolvedor, quero fazer a conexão com o banco de dados PostgreSQL, para garantir que os dados do sistema sejam salvos de forma persistente e segura.*  
**Status:** 🕒 A Fazer

**História 2 — Criar tela inicial de navegação**  
*Como usuário, quero uma tela inicial gráfica com menus de navegação claros, para acessar facilmente as funcionalidades de estoque, vendas e relatórios sem fechar a aplicação.*  
**Status:** 🕒 A Fazer

**História 3 — Criar tela de login e autenticação**  
*Como administrador, quero uma tela de autenticação para o sistema, para impedir que usuários não autorizados acessem ou modifiquem dados sensíveis.*  
**Status:** 🕒 A Fazer

**História 4 — Criar tela para o cadastro de fornecedores**  
*Como gerente, quero um formulário gráfico para cadastrar fornecedores, para manter um registro organizado.*  
**Status:** 🕒 A Fazer

**História 5 — Criar tela para o cadastro de produtos**  
*Como estoquista, quero uma tela para cadastrar novos produtos, para inserir novos itens no catálogo do sistema.*  
**Status:** 🕒 A Fazer

**História 6 — Criar tela de movimentação de saída de estoque**  
*Como vendedor, quero uma tela para buscar um produto e lançar saídas, para atualizar o saldo do estoque em tempo real conforme as vendas acontecem.*  
**Status:** 🕒 A Fazer

**História 7 — Criar listagem de contatos de fornecedores**  
*Como gerente, quero ver uma lista com todos os fornecedores e seus contatos, para facilitar a comunicação e consulta de dados quando necessário.*  
**Status:** 🕒 A Fazer

**História 8 — Criar tabela de listagem de produtos**  
*Como estoquista, quero ver uma tabela com todos os produtos cadastrados, para conferir rapidamente o inventário disponível e suas características.*  
**Status:** 🕒 A Fazer

**História 9 — Criar lançamento de itens em lote**  
*Como estoquista, quero lançar a entrada de múltiplos itens de uma só vez na mesma operação, para agilizar o processo de reposição.*  
**Status:** 🕒 A Fazer

**História 10 — Criar campos dinâmicos por tipo de produto**  
*Como estoquista, quero uma tela que adapte os campos visíveis (ex: mostrar “Validade” apenas para perecíveis), para preencher apenas as informações relevantes para cada tipo de produto.*  
**Status:** 🕒 A Fazer

**História 11 — Criar registro de logs de alterações**  
*Como administrador, quero que o sistema registre no banco quem realizou cada alteração importante, para ter rastreabilidade e controle sobre as ações dos usuários.*  
**Status:** 🕒 A Fazer

**História 12 — Criar alertas visuais de situação crítica dos produtos**  
*Como estoquista, quero visualizar um destaque visual para produtos em situação crítica (estoque baixo ou vencimento próximo), para priorizar a reposição ou promoção desses itens.*  
**Status:** 🕒 A Fazer

**História 13 — Criar dashboard com indicadores**  
*Como dono da loja, quero uma tela inicial com indicadores visuais sobre a saúde do negócio, para obter uma visão rápida dos principais dados do sistema.*  
**Status:** 🕒 A Fazer

**História 14 — Exportação de dados para arquivo**  
*Como gerente, quero exportar a lista de produtos para um arquivo externo (ex: .csv), para realizar conferências físicas ou envio de relatórios.*  
**Status:** 🕒 A Fazer

### Requisitos Não-Funcionais

**RNF-01 — Plataforma**  
O sistema deverá ser uma aplicação **desktop**, desenvolvida em **Java**, utilizando **JavaFX** para a interface gráfica.

**RNF-02 — Banco de dados**  
O sistema deverá utilizar **PostgreSQL** como sistema gerenciador de banco de dados, com conexão local via JDBC.

**RNF-03 — Funcionamento offline**  
O sistema deverá funcionar **sem dependência de internet**, considerando que banco e aplicação estarão instalados localmente.

**RNF-04 — Usabilidade**  
A interface gráfica deverá ser **intuitiva e de fácil navegação**.

**RNF-05 — Desempenho**  
As operações de consulta, cadastro e atualização deverão responder em um tempo **inferior a 2 segundos** em ambiente local.

**RNF-06 — Segurança**  
O acesso ao sistema deverá ser protegido por autenticação de usuários, garantindo que apenas usuários autorizados possam acessar certas funcionalidades e informações.

**RNF-07 — Integridade dos dados**  
O sistema deverá garantir a integridade dos dados armazenados, evitando inconsistências em operações de entrada e saída de estoque.

**RNF-08 — Manutenibilidade**  
O código do sistema deverá ser organizado em camadas, facilitando manutenção, evolução e correções futuras.

**RNF-09 — Portabilidade**  
O sistema deverá ser compatível com os sistemas operacionais **Windows** e **Linux**.

---