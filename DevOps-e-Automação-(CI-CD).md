Como diferencial do projeto, implementamos práticas de DevOps e Integração/Entrega Contínuas (CI/CD) utilizando o **GitHub Actions**.

Toda vez que um novo código é aprovado e enviado para a branch `main`, um *Workflow* automatizado (`gerar_exe.yml`) inicializa uma máquina virtual, compila o projeto e gera os executáveis nativos (o `.jar` universal e o `.exe` via Launch4j). Estes artefatos são anexados automaticamente à aba "Releases" do GitHub.

<p align="center">
  <img src="https://i.imgur.com/adsJ33e.png" alt="Pipeline de CI/CD no GitHub Actions"/>
  <br>
  <em>Figura 8 – Execução do fluxo automatizado de CI/CD</em>
</p>