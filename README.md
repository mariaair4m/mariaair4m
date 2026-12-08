
<h1 align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=45&duration=1200&pause=800&color=00FF00&background=000000EE&center=true&vCenter=true&multiline=true&width=1000&height=220&lines=Ol%C3%A1!+Eu+sou+Maria+Eduarda+Moreira;Estudante+de+Ciência+da+Computação|;Desenvolvedora+em+formação" alt="Apresentação animada" />
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
</p>

---

## 👩‍💻 Sobre mim

Olá! Sou Maria Eduarda Moreira, estudante de Ciência da Computação e apaixonada por tecnologia.

Tenho interesse em desenvolvimento de software, banco de dados, hardware e infraestrutura de TI.

Atualmente, desenvolvo projetos utilizando **Java, Python e SQL**, buscando transformar conhecimentos acadêmicos em soluções práticas e aprimorar minhas habilidades em programação.

---

## 🛠️ Tecnologias e ferramentas

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,python,mysql,html,css&theme=dark" />
</p>

## 💡 Áreas de interesse

- 💻 Desenvolvimento de software
- 🗄️ Banco de dados e SQL
- 🖥️ Hardware e infraestrutura de TI
- 🌐 Redes de computadores
- 🤖 Visão computacional

---

## 🚀 Projetos em destaque

<!-- Adicione aqui seus principais projetos -->

### 🔹 Nome do projeto
Breve descrição do projeto, seu objetivo e as tecnologias utilizadas.

**Tecnologias:** Python | Java | MySQL

[🔗 Acessar repositório](LINK_DO_REPOSITORIO)

---

## 📊 GitHub Stats


name: Atualizar GitHub Stats

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v6

      - name: Gerar estatísticas
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: stats
          options: username=mariaair4m&show_icons=true&theme=dark&bg_color=0D1117&title_color=00FF00&icon_color=00FF00&text_color=FFFFFF
          path: profile/stats.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Gerar linguagens
        uses: stats-organization/github-readme-stats-action@v2
        with:
          card: top-langs
          options: username=mariaair4m&layout=compact&langs_count=6&theme=dark&bg_color=0D1117&title_color=00FF00&text_color=FFFFFF
          path: profile/top-langs.svg
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Salvar cartões
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add profile/*.svg
          git commit -m "Atualizar GitHub Stats" || exit 0
          git push


## 📫 Contato

<p align="center">
  <a href="https://www.linkedin.com/in/maria-eduarda-moreira-692706311">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>

  <a href="assets/Maria Eduarda Moreira - Currículo.pdf">
    <img src="https://img.shields.io/badge/Meu_Currículo-00FF00?style=for-the-badge&logo=adobeacrobatreader&logoColor=black" alt="Meu Currículo"/>
  </a>

  <a href="https://github.com/mariaair4m">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

