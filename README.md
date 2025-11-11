# 📘 Gestão Acadêmica Simplificada

Aplicação web simples desenvolvida com **Flask**, projetada para demonstrar um ambiente containerizado com **Docker**.  
O projeto simula o início de um sistema de **gestão acadêmica**, servindo como base para estudos e futuras expansões com banco de dados e interface completa.

---

## 🐳 Objetivo

Demonstrar, de forma prática e didática, como criar e executar uma aplicação Python utilizando Flask dentro de um container Docker.

---

## ⚙️ Tecnologias Utilizadas

- **Python 3**
- **Flask** — framework web em Python
- **PyMySQL** — conector para comunicação com banco de dados MySQL
- **Docker** — para containerização da aplicação

---

## 🧠 Sobre o Aplicativo

O arquivo `app.py` contém uma aplicação Flask extremamente simples, que responde à rota principal (`/`) com uma mensagem HTML confirmando que o ambiente está configurado corretamente.

Essa estrutura serve como ponto de partida para um projeto maior de **Gestão Acadêmica**, no qual poderiam ser adicionados:
- Rotas para cadastro de alunos, cursos e disciplinas;
- Integração com banco de dados MySQL;
- Páginas HTML e API RESTful;
- Painel administrativo e autenticação de usuários.

Trecho principal do código (`app.py`):

```python
from flask import Flask
import os, pymysql

app = Flask(__name__)

@app.route("/")
def index():
    return "<h1>Gestão Acadêmica Simplificada</h1><p>Ambiente inicial configurado com Docker Compose ✅</p>"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

---

## 🧩 Estrutura do Projeto

```
├── app.py              # Código principal da aplicação Flask
├── Dockerfile          # Configuração do container
├── requirements.txt    # Dependências da aplicação
```

---

## 🚀 Como Executar

### 1️⃣ Clonar o repositório
```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

### 2️⃣ Construir a imagem Docker
```bash
docker build -t gestao-academica .
```

### 3️⃣ Executar o container
```bash
docker run -d -p 5000:5000 gestao-academica
```

---

## 🌐 Acessar a Aplicação

Após o container iniciar, acesse em seu navegador:

👉 [http://localhost:5000](http://localhost:5000)

Você verá a mensagem:
> Gestão Acadêmica Simplificada — Ambiente inicial configurado com Docker Compose ✅

---

## 🧠 Observação

Este projeto é **didático** e serve como base para aprendizado de:
- Flask (back-end web);
- Estruturação de containers Docker;
- Deploy de aplicações Python.

Pode ser facilmente estendido para incluir banco de dados, API REST e front-end.

---

## 👨‍💻 Autor

**Samuel Valentim Nogueira Chaves**  
📧 *[adicione seu email aqui]*  
📂 *[https://github.com/seu-usuario](https://github.com/seu-usuario)*

---
