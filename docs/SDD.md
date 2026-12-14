# SDD - Solution Design Document: NYTimes News Scraper RPA

## 1. Arquitetura e Stack Tecnológica
* **Linguagem:** Python 3.8+
* **Automação Web (Scraping):** Selenium WebDriver
* **Manipulação de Dados:** Pandas
* **Padrão de Arquitetura:** ReFramework (Robotic Enterprise Framework) adaptado para Python
* **Integração:** Cliente HTTP (`api_client.py`) para comunicação com microsserviço FastAPI
* **Infraestrutura:** Docker e WSL2 (Windows Subsystem for Linux 2)

## 2. Estrutura do Repositório
```text
├── docs/              # Documentação de negócio e arquitetura (PDD e SDD)
├── api_client.py      # Módulo de integração HTTP para envio dos dados extraídos
├── config.json        # Arquivo de configuração com os parâmetros de busca
├── Dockerfile         # Instruções para build da imagem Docker
├── main.py            # Orquestrador principal do fluxo (ReFramework)
├── requirements.txt   # Dependências do projeto Python
└── README.md          # Guia rápido de instalação e uso
```

## 3. Fluxo de Execução (ReFramework)
A automação segue a estrutura de estados do **ReFramework** para garantir resiliência e organização:
1. **Init (Inicialização):** Leitura das configurações do `config.json`, carregamento de variáveis de ambiente (`.env`) e inicialização do Selenium WebDriver.
2. **Get Transaction Data:** Navegação até a URL de busca (`https://nytimes.com`) e mapeamento dos elementos de notícias conforme os filtros aplicados.
3. **Process Transaction:** Extração dos metadados (título, data, descrição, URL), tratamento dos dados com Pandas e envio via HTTP POST para a API.
4. **End Process:** Exportação final para `noticias.csv` e `noticias.xlsx`, encerramento seguro do navegador e liberação de recursos.

## 4. Integração e Escalabilidade
* **Arquitetura Desacoplada:** O módulo `api_client.py` permite que o robô opere de forma independente ou integrado ao ecossistema orquestrado ([nytimes-orchestration](https://github.com)), enviando os dados em JSON para persistência em PostgreSQL.
* **Portabilidade:** O `Dockerfile` garante execução isolada em ambientes Linux/WSL2, eliminando problemas de compatibilidade entre versões do Google Chrome e ChromeDriver.

## 5. Tratamento de Exceções e Manutenção
* **Compatibilidade de Driver:** Em execuções locais, exige alinhamento entre a versão do navegador e o ChromeDriver (mitigado na execução via container).
* **Resiliência de Elementos:** Uso de esperas explícitas no Selenium para lidar com o carregamento dinâmico da página de resultados.
