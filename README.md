# 🚀 ETL com Python e IA Generativa

Projeto desenvolvido durante o curso de Fundamentos de Engenharia de Dados e Machine Learning, com o objetivo de criar mensagens de marketing personalizadas para clientes bancários utilizando **ETL com Python** e **IA Generativa local (Llama 3)**.

---

## 📋 Descrição

Como cientista de dados no Santander, o desafio foi:

1. **Extrair** dados de clientes a partir de uma API REST local
2. **Transformar** esses dados gerando mensagens personalizadas com IA
3. **Carregar** as mensagens de volta para a API, atualizando o perfil de cada cliente

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Descrição |
|---|---|
| Python 3.12 | Linguagem principal |
| Pandas | Leitura e manipulação do CSV |
| Requests | Consumo da API REST |
| Ollama + Llama 3 | IA Generativa local e gratuita |
| Java 21 + Spring Boot | API REST local (Santander Dev Week 2023) |
| H2 Database | Banco de dados em memória |

---

## 📁 Estrutura do Projeto

```
santander-etl/
├── etl.ipynb        # Notebook principal com o fluxo ETL
└── SDW2023.csv      # Arquivo com os IDs dos usuários
```

---

## ⚙️ Como Executar

### Pré-requisitos

- Python 3.12+
- Java 21
- [Ollama](https://ollama.com/download) instalado

### 1. Clone a API do Santander Dev Week 2023

```bash
git clone https://github.com/digitalinnovationone/santander-dev-week-2023-api
cd santander-dev-week-2023-api
```

### 2. Suba a API localmente com perfil dev

```bash
$env:JAVA_HOME = "C:\Arquivos de Programas\Java\jdk-21.0.10"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
.\gradlew bootRun --args='--spring.profiles.active=dev'
```

A API estará disponível em `http://localhost:8080`.

### 3. Acesse o H2 Console e insira os usuários

Acesse `http://localhost:8080/h2-console` com:
- **JDBC URL:** `jdbc:h2:mem:sdw2023`
- **Username:** `sdw2023`
- **Password:** *(vazio)*

Execute o SQL:

```sql
INSERT INTO TB_ACCOUNT (NUMBER, AGENCY, BALANCE, ADDITIONAL_LIMIT) VALUES ('00002-2', '0001', 0.0, 500.0);
INSERT INTO TB_ACCOUNT (NUMBER, AGENCY, BALANCE, ADDITIONAL_LIMIT) VALUES ('00003-3', '0001', 0.0, 500.0);
INSERT INTO TB_ACCOUNT (NUMBER, AGENCY, BALANCE, ADDITIONAL_LIMIT) VALUES ('00004-4', '0001', 0.0, 500.0);

INSERT INTO TB_CARD (NUMBER, AVAILABLE_LIMIT) VALUES ('**** **** **** 2222', 1000.0);
INSERT INTO TB_CARD (NUMBER, AVAILABLE_LIMIT) VALUES ('**** **** **** 3333', 1000.0);
INSERT INTO TB_CARD (NUMBER, AVAILABLE_LIMIT) VALUES ('**** **** **** 4444', 1000.0);

INSERT INTO TB_USER (NAME, ACCOUNT_ID, CARD_ID) VALUES ('Hinata', 1, 1);
INSERT INTO TB_USER (NAME, ACCOUNT_ID, CARD_ID) VALUES ('Sasuke', 2, 2);
INSERT INTO TB_USER (NAME, ACCOUNT_ID, CARD_ID) VALUES ('Sakura', 3, 3);
```

### 4. Inicie o Ollama com o modelo Llama 3

```bash
ollama serve
ollama pull llama3
```

### 5. Execute o notebook

Abra o `etl.ipynb` no VS Code ou Jupyter e execute todas as células em ordem.

---

## 🔄 Fluxo ETL

### Extract
Lê os IDs do arquivo `SDW2023.csv` e busca os dados de cada cliente via `GET /users/{id}`.

### Transform
Utiliza o **Llama 3** rodando localmente via Ollama para gerar mensagens de marketing personalizadas em português para cada cliente, enfatizando a importância dos investimentos.

### Load
Envia as mensagens geradas de volta para a API via `PUT /users/{id}`, atualizando a lista de *news* de cada usuário.

---

## ⚠️ Observações

- O usuário de **ID 1** é protegido pela API e não pode ser atualizado (restrição do código fonte original).
- A API utiliza banco **H2 em memória**, portanto os dados são perdidos ao reiniciar o servidor.
- O modelo **Llama 3** requer pelo menos **8GB de RAM** para rodar localmente.

---

## 👤 Autor

**belasoaress** — [github.com/belasoaress/santander-etl](https://github.com/belasoaress/santander-etl)
