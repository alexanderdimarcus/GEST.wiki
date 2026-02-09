### Projeto Arquitetural

A arquitetura do sistema GEST segue o modelo de **arquitetura em camadas**, com separação entre interface gráfica, lógica de negócio e acesso a dados.

A estrutura geral do sistema é composta pelas seguintes camadas:

- **Camada de Apresentação (View):** responsável pela interface gráfica desenvolvida em JavaFX.
- **Camada de Controle (Controller):** responsável por receber as ações do usuário e coordenar as operações do sistema.
- **Camada de Serviço (Service):** responsável pelas regras de negócio.
- **Camada de Acesso a Dados (DAO):** responsável pela comunicação com o banco de dados PostgreSQL via JDBC.
- **Camada de Persistência:** banco de dados PostgreSQL.

Fluxo simplificado da arquitetura:

<p align="center">
  <img src="https://i.imgur.com/4lMjtEw.png"/>
  <br>
  <em>Figura 3 – Fluxo simplificado da arquitetura</em>
</p>

### Projeto de Componentes

O sistema será organizado em pacotes (módulos) conforme sua responsabilidade, seguindo uma estrutura semelhante a:

- **view:** telas JavaFX do sistema.
- **controller:** classes responsáveis por tratar eventos da interface.
- **model:** classes que representam as entidades do sistema (Produto, Fornecedor, Usuário, etc).
- **service:** regras de negócio.
- **dao:** classes responsáveis pelo acesso ao banco de dados.
- **util/config:** classes auxiliares, como conexão com o banco.

### Propriedades e Princípios de Projeto

O projeto do sistema segue os seguintes princípios e boas práticas:

- **Separação de responsabilidades:** cada classe possui uma função específica dentro do sistema.
- **Baixo acoplamento:** as camadas do sistema se comunicam através de interfaces bem definidas.
- **Alta coesão:** classes relacionadas possuem responsabilidades similares.
- **Padrão MVC (Model-View-Controller):** separação entre dados, interface e controle.
- **Padrão DAO (Data Access Object):** isolamento da lógica de acesso ao banco de dados.