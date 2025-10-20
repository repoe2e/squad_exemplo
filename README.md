# 🛒 Projeto de Automação de Testes Web – E2E Commerce


Este projeto tem como objetivo automatizar os testes de um **e-commerce** para venda de produtos, disponível em:  
👉 [https://repoe2e.github.io/e2e-commerce-project/](https://repoe2e.github.io/e2e-commerce-project/)

A automação foi desenvolvida em **Java**, utilizando o **Selenium WebDriver** e o **JUnit 5** como framework de testes.

---

## 🚀 Tecnologias Utilizadas

- **Java 17+**
- **Maven** (gerenciador de dependências)
- **Selenium WebDriver**
- **JUnit 5**
- **WebDriverManager** (para gerenciamento automático de drivers)
- **Allure / Extent Reports** *(opcional para relatórios de testes)*

---

## 🧩 Estrutura do Projeto

e2e-commerce-automation/
├── src/
│ ├── main/
│ │ └── java/
│ │ └── br/com/e2ecommerce/core/ # Configurações base do projeto
│ └── test/
│ └── java/
│ ├── br/com/e2ecommerce/pages/ # Page Objects (mapeamento de elementos)
│ ├── br/com/e2ecommerce/tests/ # Casos de teste com JUnit 5
│ └── br/com/e2ecommerce/utils/ # Classes utilitárias
│
├── pom.xml # Arquivo de configuração do Maven
├── .gitignore
└── README.md


---

## ⚙️ Configuração do Ambiente

### **Pré-requisitos**
- Java 17+ instalado  
- Maven configurado (`mvn -v` para verificar)  
- Navegador (Chrome, Firefox, etc.)  
- IDE (IntelliJ, Eclipse ou VS Code com suporte a Java)

### **Clonar o repositório**
```bash
git clone https://github.com/seuusuario/e2e-commerce-automation.git
cd e2e-commerce-automation


mvn clean install

mvn test

```

