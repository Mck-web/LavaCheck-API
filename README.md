# 🚗 LavaCheck

Sistema web desenvolvido para agilizar o controle de entrada, acompanhamento de pátio e baixa de veículos em lava-jatos. A aplicação substitui anotações manuais em papel por um fluxo digital simples, gerando tickets de atendimento e simulando o envio de comprovantes e notificações de retirada via WhatsApp.

Projeto desenvolvido como atividade de extensão universitária (**ENGETEC**).

## 🛠️ Tecnologias Utilizadas

- **Back-end:** Python 3, FastAPI e Uvicorn
- **Front-end:** HTML5, CSS3, Bootstrap 5 e JavaScript (Fetch API)

## 📂 Estrutura do Projeto

```text
LavaCheck-API/
├── backend/
│   ├── main.py              # Rotas da API e lógica de controle em memória
│   └── requirements.txt     # Dependências do Python
└── frontend/
    ├── index.html           # Formulário de registro de entrada (Check-in)
    └── patio.html           # Painel de visualização e finalização de serviços

✨ Funcionalidades
Check-in de veículos: Registro de entrada com geração de ticket de atendimento e simulação de envio de comprovante por WhatsApp.

Controle de pátio: Visualização dos veículos em atendimento e baixa/finalização com simulação de notificação de retirada.

▶️ Como Executar Localmente
1. Back-end (FastAPI)
Acesse a pasta backend, instale as dependências e inicie o servidor:

'''Bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
2. Front-end
Abra os arquivos HTML da pasta frontend diretamente no navegador (ou sirva com um servidor estático local):

frontend/index.html — tela de registro de entrada (check-in)

frontend/patio.html — painel do pátio e finalização

Observação: Verifique se a URL base da API configurada no JavaScript do front-end corresponde ao endereço em que o uvicorn está rodando (ex.: http://127.0.0.1:8000).

📌 Status e Próximos Passos
Atualmente os dados ficam armazenados em memória (reiniciar o servidor limpa os registros).

Próximas melhorias planejadas: persistência em banco de dados, integração real com API de WhatsApp e refinamentos visuais/funcionais.


---
