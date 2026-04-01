# 📱 Controle de Leitura - Flutter

## 📌 Descrição
Aplicativo desenvolvido em Flutter como atividade prática da disciplina de Desenvolvimento Mobile.

O app simula um sistema de controle de leitura com cadastro, login fictício e listagem dos últimos 5 livros lidos, sem uso de backend ou banco de dados.

---

## 🚀 Funcionalidades

- Cadastro de usuário
- Login fictício
- Navegação entre telas
- Exibição dos últimos 5 livros lidos
- Validação simples de campos
- Mensagem de boas-vindas na tela inicial

---

## 📱 Telas

### 📝 Cadastro
- Campos: nome, e-mail e senha
- Validação básica
- Após cadastro, navega para a tela de login

### 🔐 Login
- Campos: e-mail e senha
- Validação simples
- Ao entrar, vai para a tela Home

### 🏠 Home
- Exibe mensagem de boas-vindas com o nome do usuário
- Lista os últimos 5 livros lidos
- Não permite voltar para a tela de login após entrar

---

## 🧠 Conceitos utilizados

- Flutter e Dart
- StatelessWidget e StatefulWidget
- Navigator e pushReplacement
- ListView.builder
- Controllers com TextEditingController
- Organização em pastas
- Validação de formulário de forma simples

---

## 📂 Estrutura do projeto

```bash
lib/
├── main.dart
└── screens/
    ├── cadastro_screen.dart
    ├── login_screen.dart
    └── home_screen.dart
```

---

## ▶️ Como executar o projeto

### 1. Clonar ou baixar o projeto
```bash
git clone <URL_DO_REPOSITORIO>
```

### 2. Entrar na pasta do projeto
```bash
cd controle_leitura_flutter
```

### 3. Baixar as dependências
```bash
flutter pub get
```

### 4. Executar o app
```bash
flutter run
```

---

## ✅ Requisitos

- Flutter instalado
- Dart instalado
- VS Code ou Android Studio
- Emulador Android/iOS ou celular conectado

---

## 👨‍💻 Autor

Projeto desenvolvido por **Lucas Medeira** como atividade do curso de **Análise e Desenvolvimento de Sistemas**.
