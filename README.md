# NYTimes - Automação RPA com ReFramework, Docker e WSL2 para coleta de notícias

## 📌 Descrição

Este projeto é uma automação RPA desenvolvida em **Python** seguindo boas práticas, utilizando **Selenium** para extrair notícias do site [The New York Times](https://www.nytimes.com/search).

Os dados extraídos são:

- **Título da notícia**
- **Data da publicação**
- **Descrição**
- **URL**




As notícias são salvas e é gerado um arquivo (`noticias.csv`) na raiz do projeto com dados extraídos.

## 📄 Documentação do Projeto (PDD & SDD)
Este projeto segue padrões corporativos de documentação RPA:
* [📋 PDD (Process Definition Document)](./docs/PDD.md) — Mapeamento do processo (As-Is / To-Be), escopo e regras de negócio.
* [⚙️ SDD (Solution Design Document)](./docs/SDD.md) — Arquitetura ReFramework, stack técnica, integração via API e containerização.




## 📽️ Demonstração

### Execução Local
https://github.com/user-attachments/assets/9985e790-60a4-434e-a34a-0e1c4f1fdace


### Relatório gerado
![Relatorio Excel](https://github.com/user-attachments/assets/07ee2c78-ac0a-446b-86ae-b223e2c54578)


### Execução via docker

<img width="1358" height="473" alt="exec docker noticias" src="https://github.com/user-attachments/assets/85dcdf62-ee62-49c9-baa9-559a71ac0418" />


---

## 🛠️ Tecnologias e Ferramentas Utilizadas

- **Python** 🐍
- **Selenium WebDriver** 🌐
- **Pandas** 📊
- **ReFramework** (Robotic Enterprise Framework) 🤖
- **Docker** 🐳
- **WSL2 (Windows Subsystem for Linux 2)** 💻

---

## 📂 Estrutura do Projeto

```
📦 NYTimesScraper-RPA
├── 📜 config.json        # Configuração com parâmetros de busca
├── 📜 main.py            # Script principal que gerencia o fluxo
├── 📜 Dockerfile         # Configuração para containerização
├── 📜 requirements.txt   # Dependências do projeto
├── 📜 README.md          # Documentação do projeto
```

---

## ⚙️ Configuração e Execução

### 🔹 **1. Pré-requisitos**

Antes de rodar a aplicação, certifique-se de ter instalado:

- **Python 3.8+**
- **Docker e Docker Desktop (com integração WSL2 ativada)**
- **WSL2** configurado e habilitado para o Docker

### 🔹 **2. Clonar o Repositório**

```bash
git clone https://github.com/fellipeafonseca/prj_python-automacao-noticias-newYorkTimes.git

```

### 🔹 **3. Configurar as Variáveis no Config**

Abra o arquivo `config.json` e edite os valores conforme necessário:

```json
{
   "url": "https://www.nytimes.com/search",  /* Link de Busca de dados*/
    "frase": "grape",                        /*Palavra ou frase a ser procurada nas notícias*/
    "meses": 0,                              /*Quantidade de meses anteriores para busca de notícias*/
    "idioma": "en",                        /*idioma*/
    "tipo": "article",                     /*Tipo de notícias a serem procuradas*/
    "ordenacao":"newest"                  /*Ordenação dos resultados newest (mais novo)*/
}
```

### 🔹 **4. Executar no Docker**

Ter instalado o Docker na sua máquina (https://docs.docker.com/desktop/setup/install/windows-install/), após isso rodar: 

```powershell
docker compose build
docker compose up
```

---

## 📝 Observações

- Certifique-se de que o **ChromeDriver** está compatível com a versão do Google Chrome instalada.
- Se o Docker não estiver rodando no **WSL2**, verifique as configurações no **Docker Desktop**.

---

## 🏆 Contribuições

Melhorias futuras para implementação:
~~- Criar um microserviço de API + Banco de Dados para salvar os dados extraídos (https://github.com/fellipeafonseca/prj_python-api-nytimes). Deixando uma estrutura dessa forma:~~

```  
- [ Scraper (Docker + Selenium) ]
              │
              ▼
        HTTP POST (JSON)
              │
              ▼
[ API FastAPI (Docker) ]
              │
              ▼
        Banco de Dados
```


- Estruturação melhor do reframework separando as responsabilidades em novas classes;

Fique à vontade para abrir um **Pull Request** ou relatar problemas na aba **Issues**!


