# 🏠 RENT - Solução Imobiliária Inteligente

### 📋 Descrição do Projeto
O **RENT** é um **CRM imobiliário inteligente** desenvolvido para otimizar o trabalho de corretores e gestores de imóveis.  
Seu objetivo é reduzir o tempo gasto com tarefas manuais e aumentar a eficiência no acompanhamento de **leads**, **imóveis** e **negociações**, utilizando **automação** e **inteligência artificial**.

A plataforma será capaz de:
- Receber atualizações via **WhatsApp (texto e áudio)**;
- Interpretar mensagens automaticamente com **IA (NLP e transcrição)**;
- Atualizar cadastros e status no CRM de forma autônoma;
- Disponibilizar um **painel web** para acompanhamento manual e relatórios.

---

### 🧱 Estrutura do Projeto
rent_crm/
│
├── backend/ # API principal (FastAPI + SQLAlchemy)
│ ├── main.py # Ponto de entrada da aplicação
│ ├── database.py # Conexão com banco de dados MySQL
│ ├── models/ # Modelos ORM
│ ├── routes/ # Rotas e endpoints
│ ├── schemas/ # Validação de dados (Pydantic)
│ ├── utils/ # Funções auxiliares (IA, formatação, etc.)
│ ├── requirements.txt # Dependências do projeto
│ └── .env # Variáveis de ambiente (configurações)
│
├── frontend/ # Interface web (Bootstrap 5)
│ ├── index.html
│ ├── assets/
│ ├── css/
│ └── js/
│
├── docs/ # Documentação e diagramas
│ ├── MER.png # Modelo Entidade-Relacionamento
│ └── README.md
│
└── .gitignore

## 💻 Tecnologias Utilizadas

| Camada                 | Tecnologias                                                   |
| ---------------------- | ------------------------------------------------------------- |
| **Backend**            | FastAPI, SQLAlchemy, Pydantic                                 |
| **Banco de Dados**     | MySQL                                                         |
| **Frontend**           | Bootstrap 5, HTML5, CSS3, JavaScript                          |
| **IA / Automação**     | Processamento de Linguagem Natural (NLP), Whisper API (áudio) |
| **Infraestrutura**     | Python 3.11+, Uvicorn, dotenv                                 |
| **Controle de Versão** | Git + GitHub                                                  |

## 👥 Autores e Créditos

Desenvolvido por: Guilherme Abreu
Orientação e apoio técnico: Danilo Medeiros

## 🧩 Modelo Entidade-Relacionamento

