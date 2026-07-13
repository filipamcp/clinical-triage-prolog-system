# Sistema Inteligente de Apoio à Decisão - Triagem SNS24

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![SWI-Prolog](https://img.shields.io/badge/SWI--Prolog-Logic%20Programming-red?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Weka-Machine%20Learning-orange?style=for-the-badge)
![Flask](https://img.shields.io/badge/Flask-Web%20Backend-green?style=for-the-badge&logo=flask&logoColor=white)

Um sistema pericial distribuído desenvolvido para simular e apoiar a triagem clínica baseada nos protocolos da linha SNS24. Este projeto cruza Inteligência Artificial Simbólica (motores de inferência lógica) com Machine Learning, oferecendo uma interface Web interativa para o despiste de sintomas e atribuição de prioridades clínicas.

## 🏗️ Arquitetura do Sistema

O sistema está desenhado numa arquitetura modular que separa o raciocínio lógico da interface do utilizador:

1. **Motor de Inferência (SWI-Prolog):** Atua como o cérebro do sistema, processando regras clínicas estritas, gerindo a base de dados dinâmica de sintomas do doente e calculando a probabilidade do quadro clínico.
2. **Machine Learning (Weka):** Árvores de decisão (algoritmo J48) treinadas no Weka e traduzidas de forma transparente para regras Prolog, aplicadas a 5 grupos de sintomas distintos (Vias Aéreas, Ingestão, Fármacos, Dermatologia e Oftalmologia).
3. **Backend API (Python/Flask + PySWIP):** Uma API REST *stateless* que intermedeia a comunicação entre a base de conhecimento Prolog e o cliente. Faz a injeção dinâmica de factos lógicos isolados por sessão de utilizador.
4. **Frontend Web (HTML/JS/CSS):** Uma Single Page Application (SPA) que simula um chat responsivo, apresentando perguntas dinâmicas (sim/não/não sei ou escalas numéricas) e renderizando o diagnóstico final.

---

## ✨ Funcionalidades Principais

- **Descoberta Dinâmica de Doenças:** O motor Prolog decide de forma inteligente qual a próxima pergunta a fazer com base nas respostas anteriores, otimizando o funil de triagem (*Fast-Track*).
- **Cálculo Probabilístico:** Algoritmo que avalia o peso de cada sintoma reportado, gerando uma percentagem de confiança no diagnóstico final.
- **Múltiplos Protocolos:** Avaliação de condições que vão desde asma e alergias alimentares até quadros severos de anafilaxia e angioedema.
- **Gestão de Sessões Web:** Backend concebido com *locks* de segurança (Mutex) para permitir que a instância global do PySWIP processe de forma segura diferentes pacientes em simultâneo.

---

## 📂 Estrutura do Projeto

A lógica está dividida em módulos rigorosos para facilitar a escalabilidade:

* `Motor/`: Mecanismos centrais de triagem, inferência e matemática probabilística.
* `Conhecimento/`: Base de conhecimento e mapeamento de protocolos clínicos (Ação, Prioridade, Justificação).
* `Dicionario/`: Tradução de factos lógicos para linguagem natural, definindo os pesos de gravidade clínica.
* `RegrasWeka/`: Modelos J48 exportados do Weka e convertidos em regras de suporte à decisão.
* `Interface/`: Módulos de fallback e adaptação para interação via terminal ou web.
* `web/`: Código-fonte da aplicação Python (backend) e ficheiros estáticos (frontend).

---

## ⚙️ Pré-requisitos e Instalação

Para correr este sistema localmente, irás precisar de:
1. **Python 3.8+**
2. **SWI-Prolog** instalado e adicionado às variáveis de ambiente (PATH) do sistema operativo para o PySWIP funcionar corretamente.

### Passos de Instalação

1. Clona o repositório para a tua máquina:
```bash
git clone [https://github.com/teu-utilizador/sns24-triage-expert-system.git](https://github.com/teu-utilizador/sns24-triage-expert-system.git)
cd sns24-triage-expert-system

```

2. Instala as dependências Python:
```bash
pip install -r web/requirements.txt

```

*(Dependências incluídas: `flask>=3.0.0`, `pyswip>=0.3.0`, `waitress>=3.0.0`)*.

---

## 🚀 Guia de Execução

O sistema possui um ponto de entrada dedicado para a aplicação Web. Na raiz do projeto, executa:

```bash
python web/backend/app.py

```

Após o arranque bem-sucedido, o terminal indicará que a base de conhecimento Prolog foi carregada com sucesso.
Abre o teu navegador web em:
👉 **`http://127.0.0.1:5000/`**

---

## 👥 Autores
* **Filipa de Castro**
* **Rodrigo Abreu**
* **Pedro Neves**
* **Sérgio Carvalho**
* **Afonso Leite**

Este projeto foi desenvolvido com foco na aplicação prática de Sistemas de Apoio à Decisão e Inteligência Artificial na área da saúde.

---

*Aviso: Este projeto tem fins puramente académicos e demonstrativos. Não substitui o aconselhamento médico profissional ou o contacto com as linhas de emergência (112 / 808 24 24 24).*

```

Não te esqueças de substituir `[https://github.com/teu-utilizador/sns24-triage-expert-system.git](https://github.com/teu-utilizador/sns24-triage-expert-system.git)` pelo URL verdadeiro do teu projeto no bloco "Passos de Instalação"! Se precisares de ajustar mais alguma coisa, é só dizer.

```
