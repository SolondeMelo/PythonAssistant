# **# 🐍 Python Assistant Coder**

# 

# **Aplicação web interativa desenvolvida em \*\*Python\*\* com \*\*Streamlit\*\* e \*\*Groq API\*\*, projetada para atuar como um assistente pessoal de programação voltado a iniciantes. O assistente responde exclusivamente a dúvidas de desenvolvimento, estruturando cada resposta de forma didática com explicação conceitual, código comentado, detalhamento técnico e links para a documentação oficial.**

# 

# **## 📋 Funcionalidades**

# 

# **\* \*\*Foco Exclusivo em Programação:\*\* Direciona o atendimento apenas para dúvidas sobre Python, algoritmos, estruturas de dados, bibliotecas e frameworks.**

# **\* \*\*Respostas Estruturadas:\*\* Todas as respostas seguem um padrão didático dividido em:**

# &#x20; **1. \*\*Explicação Clara:\*\* Conceito direto ao ponto.**

# &#x20; **2. \*\*Exemplo de Código:\*\* Código em Python comentado.**

# &#x20; **3. \*\*Detalhes do Código:\*\* Explicação passo a passo da lógica e funções utilizadas.**

# &#x20; **4. \*\*Documentação de Referência:\*\* Link direto para a documentação oficial (`docs.python.org` ou biblioteca relacionada).**

# **\* \*\*Histórico na Sessão:\*\* Mantém o contexto da conversa enquanto a aplicação estiver aberta.**

# **\* \*\*Configuração Segura:\*\* A chave da API da Groq é inserida diretamente pela interface lateral, sem necessidade de expô-la no código-fonte.**

# 

# **## 🤖 Modelo de IA Utilizado**

# 

# **Por padrão, este projeto está configurado para utilizar o modelo \*\*`openai/gpt-oss-20b`\*\* através da API da Groq.**

# 

# **Caso deseje utilizar outro modelo de linguagem (LLM) disponível na plataforma da Groq, é necessário alterar diretamente o código no arquivo `PythonAssistant\_2.py`:**

# 

# **\* \*\*Onde alterar:\*\* Dentro do bloco de captura do chat (`if prompt := st.chat\_input(...)`), na chamada `client.chat.completions.create(...)` (por volta da \*\*linha 120\*\* do arquivo `PythonAssistant\_2.py`), substitua o valor do parâmetro `model`:**

# 

# **```python**

# **chat\_completion = client.chat.completions.create(**

# &#x20;   **messages = messages\_for\_api,**

# &#x20;   **model = "openai/gpt-oss-20b", # <-- Altere aqui pelo ID do modelo desejado na Groq**

# &#x20;   **temperature = 0.7,**

# &#x20;   **max\_tokens = 2048,**

# **)**

# **```**

# 

# **\*(Certifique-se de que o modelo escolhido esteja ativo na sua conta da Groq e seja compatível com chat/texto).\***

# 

# **## ⚙️ Pré-requisitos (Antes de começar)**

# 

# **Para executar este projeto sem conflitos de dependências, é necessário preparar o ambiente antes de rodar o código:**

# 

# **1. \*\*Instalar o Anaconda:\*\***

# &#x20;  **\* Antes de tudo, baixe e instale a distribuição \*\*Anaconda\*\* (que inclui o Python e o gerenciador de ambientes `conda`) através do site oficial: \[anaconda.com/download](https://www.anaconda.com/download).**

# **2. \*\*Obter uma API Key da Groq:\*\***

# &#x20;  **\* Crie uma conta gratuita e gere sua chave de acesso em: \[console.groq.com/keys](https://console.groq.com/keys).**

# 

# **## 🚀 Como Executar o Projeto**

# 

# **Siga o passo a passo abaixo utilizando o \*\*Anaconda Prompt\*\* (Windows) ou o \*\*Terminal\*\* (Linux/macOS):**

# 

# **### 1. Navegue até a pasta do projeto**

# 

# **Abra o terminal e acesse o diretório onde os arquivos (`PythonAssistant\_2.py` e `requirements.txt`) estão salvos:**

# 

# **```bash**

# **cd caminho/para/a/pasta/do/projeto**

# **```**

# 

# **### 2. Crie um ambiente virtual**

# 

# **Crie um ambiente isolado com Python 3.13 chamado `python-assistant`:**

# 

# **```bash**

# **conda create --name python-assistant python=3.13**

# **```**

# 

# **### 3. Ative o ambiente virtual**

# 

# **Ative o ambiente recém-criado antes de instalar as bibliotecas:**

# 

# **\* \*\*No Windows / Linux / macOS:\*\***

# 

# **```bash**

# **conda activate python-assistant**

# **```**

# 

# **\*(Caso utilize versões mais antigas do terminal Unix, use: `source activate python-assistant`)\***

# 

# **### 4. Instale o `pip` e as dependências do projeto**

# 

# **Com o ambiente ativado, instale o gerenciador `pip` e todas as bibliotecas listadas no arquivo `requirements.txt` (incluindo `streamlit==1.49.1` e `groq==0.31.0`):**

# 

# **```bash**

# **conda install pip**

# **pip install -r requirements.txt**

# **```**

# 

# **### 5. Execute a aplicação**

# 

# **Inicie o servidor local do Streamlit executando o arquivo principal:**

# 

# **```bash**

# **streamlit run PythonAssistant\_2.py**

# **```**

# 

# **### 6. Utilize o Assistente**

# 

# **1. O navegador abrirá automaticamente no endereço local (geralmente `http://localhost:8501`).**

# **2. Na barra lateral à esquerda, cole a sua \*\*API Key da Groq\*\* no campo \*"Insira sua API Key Groq"\*.**

# **3. Digite sua dúvida no campo de chat na parte inferior da tela e pressione \*\*Enter\*\*.**

# 

# **## 💡 Exemplos de Perguntas para Testar**

# 

# **\* \*"Como crio um hello world em Python?"\***

# **\* \*"Qual a sintaxe de um loop for em Python?"\***

# **\* \*"Como eu uso a função map em Python? Me dê um exemplo com lambda."\***

# 

# **## 🧹 Encerrando e Limpando o Ambiente (Opcional)**

# 

# **Para parar a execução do Streamlit, pressione `Ctrl + C` no terminal.**

# 

# **Se desejar desativar o ambiente virtual após o uso:**

# 

# **```bash**

# **conda deactivate**

# **```**

# 

# **Caso queira remover completamente o ambiente virtual da sua máquina no futuro:**

# 

# **```bash**

# **conda remove --name python-assistant --all**

# **```**

# 

# **## 🛠️ Tecnologias Utilizadas**

# 

# **\* \*\*Python 3.13\*\***

# **\* \*\*Streamlit\*\* (Interface Web)**

# **\* \*\*Groq SDK\*\* (Integração com LLM utilizando por padrão o modelo `openai/gpt-oss-20b`)**

