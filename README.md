# ciberseguranca_dio
Projetos de cibersegurança em Python - DIO

🛡️ Cibersegurança em Python

Este repositório contém projetos de **cibersegurança** desenvolvidos em Python para **estudo e simulações**.

---

## 📁 Projetos

- [ransware.py](ransware.py) - Simulação de um ransware
- [descriptografador.py](descriptografador.py) - Descriptografia de arquivos
- [keylogger.py](keylogger.py) - Keylogger para captura de teclas

---

## 🛠️ Ferramentas Utilizadas

- Python 3.x
- PyInstaller (para empacotar em .exe)
- GitHub para versionamento

---

## 📦 Como Empacotar para Windows (PyInstaller)

```bash
pip install pyinstaller
pyinstaller --onefile ransware.py
```

---

## 🎯 **Objetivo de Cada Exercício**

### 1. **Simulação de Ransware**
- **Objetivo**: Entender como um **ransware** funciona, incluindo a **criptografia de arquivos** e a **geração de uma chave de criptografia**.
- **Importância**: Aprender sobre ataques cibernéticos e como proteger sistemas contra eles.

### 2. **Descriptografador de Arquivos**
- **Objetivo**: Aprender como **descriptografar arquivos** que foram criptografados por um ransware.
- **Importância**: Entender como **restaurar dados** após um ataque de ransomware.

### 3. **Keylogger Simples**
- **Objetivo**: Entender como um **keylogger** captura teclas digitadas em um sistema.
- **Importância**: Aprender sobre **segurança de sistemas** e **proteção contra rastreamento**.

---

## 🧰 **Ferramentas Usadas**

### 1. **Simulação de Ransware**
- **Ferramentas**:
  - **Python 3.x**
  - **Biblioteca `cryptography`** (para criptografia de arquivos)
  - **PyInstaller** (para empacotar o script em `.exe`)

### 2. **Descriptografador de Arquivos**
- **Ferramentas**:
  - **Python 3.x**
  - **Biblioteca `cryptography`** (para descriptografia de arquivos)

### 3. **Keylogger Simples**
- **Ferramentas**:
  - **Python 3.x**
  - **Biblioteca `keyboard`** (para capturar teclas digitadas)

---

## ✅ **Funcionalidades Implementadas**

### 1. **Simulação de Ransware**
- **Criptografa arquivos** no diretório atual.
- **Gera uma chave de criptografia** para ser usada no descriptografador.
- **Cria um arquivo de resgate** (simulação de ransomware).
- **Ignora pastas e arquivos importantes** (como `.git`, `logs`, etc.).

### 2. **Descriptografador de Arquivos**
- **Descriptografa arquivos** usando a chave de criptografia gerada.
- **Restaura os arquivos originais**.
- **Ignora pastas e arquivos importantes** (como `.git`, `logs`, etc.).

### 3. **Keylogger Simples**
- **Captura teclas digitadas** em tempo real.
- **Grava as teclas em um arquivo de log** (ex: `log.txt`).
- **Encerra o programa ao pressionar a tecla `ESC`**.
- **Ignora teclas específicas** (como `Ctrl`, `Alt`, `Shift`, etc.).

## 🧠 Conclusão

Esses exercícios me ajudaram a entender conceitos básicos de cibersegurança, como:
- Criptografia e descriptografia.
- Simulação de ataques.
- Trabalho com ferramentas de segurança.
- Empacotamento de scripts para distribuição.


## 🚨 Aviso Final

- Este repositório é apenas para **estudo e simulações**.
- Não use os scripts em sistemas sem permissão.
- Em ambientes reais, ferramentas como ransware ou keylogger podem ser consideradas invasão de privacidade.
