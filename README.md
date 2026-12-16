# Tela-Login
https://pssilva3569.github.io/Tela-Login/

Sistema de Autenticação front-end desenvolvido com HTML, CSS e JavaScript puro, simulando o fluxo de validação de credenciais e redirecionamento de usuário.

## 🚀 Funcionalidades

- **Validação de campos obrigatórios:** Impede o envio do formulário caso o e-mail ou a senha estejam vazios.
- **Aceite de termos de uso:** Exige a marcação do checkbox antes de liberar o acesso.
- **Autenticação simulada:** Verifica e-mail e senha contra uma lista pré-cadastrada de usuários em JavaScript.
- **Redirecionamento:** Encaminha o usuário autenticado para a página inicial (`home.html`) e exibe alertas em caso de erro.

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estruturação semântica das páginas (`index.html` e `home.html`).
- **CSS3:** Estilização da interface, gradiente de fundo e layout centralizado.
- **JavaScript (ES6+):** Manipulação do DOM, validação de formulário e lógica de login.
- **Bootstrap Icons:** Ícones vetoriais via CDN.

## 📂 Estrutura de Arquivos

```text
Tela-Login/
├── index.html   # Tela principal de login e lógica de autenticação
├── home.html    # Página de destino após o login bem-sucedido
└── README.md    # Documentação do projeto
```

## 🔐 Credenciais de Teste

Para testar o acesso ao sistema, utilize um dos usuários cadastrados na simulação:

| Nome | E-mail | Senha |
| :--- | :--- | :--- |
| Paloma | `paloma@gmail.com` | `pa123456` |
| Miguel | `mguel12@gmail.com` | `123456mg` |
| Cristina | `cris@gmail.com` | `123cr456` |

## 💻 Como Executar

1. Clone este repositório ou baixe os arquivos:
   ```bash
   git clone https://github.com
   ```
2. Acesse a pasta do projeto e abra o arquivo `index.html` diretamente no seu navegador de preferência (ou utilize a extensão *Live Server* no VS Code).

