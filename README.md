# 🚗 LavaCheck

Sistema web desenvolvido para agilizar o controle de entrada, acompanhamento de pátio e baixa de veículos em lava-jatos. A aplicação substitui anotações manuais em papel por um fluxo digital simples, gerando tickets de atendimento e simulando o envio de comprovantes e notificações de retirada via WhatsApp.

Projeto desenvolvido como atividade de extensão universitária (**ENGETEC**).

---

## 🛠️ Tecnologias Utilizadas

* **Back-end:** Python 3, FastAPI e Uvicorn
* **Front-end:** HTML5, CSS3, Bootstrap 5 e JavaScript (Fetch API)

---

## 📂 Estrutura do Projeto

```text
LavaCheck-API/
├── backend/
│   ├── main.py              # Rotas da API e lógica de controle em memória
│   └── requirements.txt     # Dependências do Python
└── frontend/
    ├── index.html           # Formulário de registro de entrada (Check-in)
    └── patio.html           # Painel de visualização e finalização de serviços
