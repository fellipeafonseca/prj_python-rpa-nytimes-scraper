# PDD - Process Definition Document: NYTimes News Scraper RPA

## 1. Visão Geral
* **Objetivo:** Automatizar a pesquisa, filtragem e extração de notícias do portal *The New York Times* com base em palavras-chave e períodos específicos.
* **Problema atual:** A coleta manual de matérias jornalísticas para clipping, análise de mercado ou monitoramento de temas exige navegação repetitiva, aplicação manual de filtros e cópia de dados para planilhas, tornando o processo lento e sujeito a falhas.
* **Benefícios esperados:** Redução drástica no tempo de coleta de dados, padronização das informações extraídas e entrega imediata de relatórios estruturados (`.csv` e `.xlsx`) ou integração via API.

## 2. Escopo do Processo
* **Incluído:**
  * Acesso automatizado à página de busca do *The New York Times*.
  * Aplicação de filtros dinâmicos (palavra-chave/frase, período em meses, idioma, tipo de conteúdo e ordenação).
  * Extração de **Título**, **Data de Publicação**, **Descrição** e **URL**.
  * Exportação dos resultados para planilhas estruturadas e envio via cliente HTTP para a API de persistência.
* **Não incluído:**
  * Tradução automática do conteúdo extraído ou quebra de paywall de matérias restritas.

## 3. Fluxo do Processo

### Como era (As-Is)
1. O analista acessava o site do *The New York Times* manualmente.
2. Digitava o termo de busca e selecionava os filtros de data e ordenação.
3. Copiava título, data, resumo e link de cada notícia relevante para uma planilha Excel.

### Como ficou (To-Be)
1. O usuário define os parâmetros de busca no arquivo `config.json`.
2. O robô (executado localmente ou via container Docker) realiza a navegação, aplica os filtros e extrai os dados automaticamente.
3. A automação consolida os registros, gera os arquivos `noticias.csv` e `noticias.xlsx` e envia os dados via `api_client.py` para armazenamento no banco de dados.

## 4. Regras de Negócio e Parâmetros
* **RN01 (Parametrização):** Toda busca deve respeitar os critérios definidos no `config.json` (`frase`, `meses`, `idioma`, `tipo` e `ordenacao`).
* **RN02 (Ordenação):** Por padrão, os resultados são coletados a partir dos mais recentes (`newest`).
* **RN03 (Saída e Integração):** O processo só é considerado concluído após a geração íntegra dos arquivos de saída e/ou confirmação de envio para a API.
