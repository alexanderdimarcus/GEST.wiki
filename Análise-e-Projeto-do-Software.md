### Projeto Arquitetural

A arquitetura do sistema GEST segue o modelo lógico de **arquitetura em camadas**, garantindo a separação entre a interface com o usuário, a regra de negócio e a persistência de dados.

A estrutura foi desenhada sob a ótica do padrão MVC combinado com o padrão DAO, estabelecendo o seguinte fluxo:
1. **Camada de Apresentação:** Recebe a interação do usuário.
2. **Camada de Serviço/Domínio:** Valida as regras de negócio.
3. **Camada de Acesso a Dados:** Executa as instruções no banco.

<p align="center">
  <img src="https://i.imgur.com/4lMjtEw.png"/>
  <br>
  <em>Figura 6 – Fluxo simplificado da arquitetura (Apresentação, Lógica e Dados)</em>
</p>

### Projeto de Componentes

Fisicamente, a arquitetura lógica descrita acima foi modularizada através de um **Diagrama de Pacotes**. O sistema está organizado em namespaces isolados para facilitar a manutenibilidade e a importação de dependências:

- `app`: Contém os arquivos de inicialização (Launcher) e os controladores das telas JavaFX (MainFX, LoginFX).
- `core`: Atua como o "coração" do sistema, contendo todas as entidades (Produto, Fornecedor, Usuario), classes abstratas, interfaces e classes utilitárias de segurança (Seguranca, Sessao).
- `dao`: Componentes focados exclusivamente na persistência de dados (ConexaoBD, ProdutoDAO, etc), traduzindo as chamadas do sistema para comandos SQL.

<p align="center">
  <img src="https://i.imgur.com/1DoJnki.png"/>
  <br>
  <em>Figura 7 – Diagrama UML de Pacotes</em>
</p>

### Propriedades e Princípios de Projeto

O projeto do GEST foi fundamentado em sólidos princípios de Orientação a Objetos, garantindo manutenibilidade, escalabilidade e baixo acoplamento entre os componentes. Abaixo estão os principais conceitos aplicados, com exemplos retirados da base real de código:

**1. Abstração e Herança**

Para evitar duplicação de código e modelar o domínio corretamente, a classe `Produto` foi definida como abstrata. Ela encapsula os atributos e métodos universais, permitindo que subclasses específicas herdem e estendam esse comportamento de acordo com suas regras de negócio.

*Trecho do sistema (core/Produto.java e core/ProdutoPerecivel.java):*

```java
public abstract class Produto implements IRelatorio {
    protected String descricao;
    protected String categoria;
    protected int codigo;
    // ... construtores e atributos encapsulados

    public abstract void exibirDetalhes(); // Obriga as filhas a implementarem
}
```
```java
public class ProdutoPerecivel extends Produto {
    private Date dataValidade;

    public ProdutoPerecivel(int codigo, String descricao, String categoria, int qntdDisp, double valorUnitVenda, double percentualLucro, Fornecedor fornecedor, String fabricante, Date dataValidade) {
        super(codigo, descricao, categoria, qntdDisp, valorUnitVenda, percentualLucro, fornecedor, fabricante);
        this.dataValidade = dataValidade;
    }
}
```

 
**2.Separação de Responsabilidades (Padrão DAO e MVC)**

A regra de negócio e o acesso a dados estão estritamente isolados da interface gráfica. A classe MainFX (View) não realiza nenhuma instrução SQL; ela interage com a camada DAO, que cuida exclusivamente da persistência usando JDBC.

**_Trecho do sistema (dao/ProdutoDAO.java):_**
```java
public class ProdutoDAO {
    // A classe encapsula a conexão JDBC e as queries SQL, isolando a complexidade
    public void salvar(Produto p) throws SQLException {
        String sql = "INSERT INTO produtos (codigo, descricao, categoria, quantidade, valor_venda, percentual_lucro, fornecedor_id, tipo_produto, data_validade, fabricante, meses_garantia) " +
                     "VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)";
        // ... preparação do PreparedStatement e execução
    }
}
```

**3.Polimorfismo e Uso de Interfaces**

O sistema utiliza polimorfismo tanto na implementação de contratos quanto na instanciação de objetos. A interface IRelatorio define o comportamento de formatação, enquanto a camada DAO utiliza os recursos modernos do Java (Switch Expressions e Pattern Matching) para instanciar e manipular as subclasses dinamicamente.

_**Trecho do sistema (core/Produto.java e dao/ProdutoDAO.java):**_

```java
// Implementação do contrato da interface na classe abstrata
    @Override
    public void imprimirRelatorio() { gerarCabecalho(); gerarCorpo(); exibirDetalhes(); }

    // Retorno polimórfico no DAO instanciando a classe filha correta
    p = switch (tipo) {
        case "COSMETICO" -> {
            Date validadeCos = rs.getDate("data_validade");
            yield new Cosmetico(codigo, descricao, categoria, qtd, valor, lucro, f, validadeCos, fabricante);
        }
        case "ELETRONICO" -> {
            int garantia = rs.getInt("meses_garantia");
            yield new Eletronico(codigo, descricao, categoria, qtd, valor, lucro, f, fabricante, garantia);
        }
        case "PERECIVEL" -> {
            Date validadePer = rs.getDate("data_validade");
            yield new ProdutoPerecivel(codigo, descricao, categoria, qtd, valor, lucro, f, fabricante, validadePer);
        }
        default -> p;
    };