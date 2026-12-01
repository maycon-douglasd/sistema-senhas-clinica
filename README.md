
# 🏥 Sistema de Senhas para Clínica / UBS

Sistema web para gerenciamento de filas de atendimento em Clínicas e Unidades Básicas de Saúde (UBS), com emissão de senhas normais e preferenciais organizadas por setor de atendimento.

## 📋 Sobre o Projeto

O Sistema de Senhas para Clínica / UBS foi desenvolvido com o objetivo de simular uma solução de gerenciamento de filas utilizada em unidades de saúde.

A aplicação permite organizar a emissão de senhas por setor, gerar atendimentos preferenciais, imprimir comprovantes e manter a sequência de numeração mesmo após atualizar ou fechar a página.

O projeto busca demonstrar como a tecnologia pode contribuir para a organização dos atendimentos e facilitar o controle de filas em ambientes de saúde.

## 🚀 Funcionalidades

* ✅ Emissão de senhas normais
* ✅ Emissão de senhas preferenciais
* ✅ Controle independente por setor de atendimento
* ✅ Impressão de comprovantes de atendimento
* ✅ Persistência de dados utilizando Local Storage
* ✅ Continuidade da numeração após atualizar a página
* ✅ Reinicialização automática dos contadores diariamente
* ✅ Interface responsiva para computadores e dispositivos móveis

## 🏥 Setores Disponíveis

* Dentista (DEN)
* Enfermagem (ENF)
* Farmácia (FAR)
* Médico (MED)
* Vacinação (VAC)

## 📸 Demonstração

### Tela Inicial

<p align="center">
  <img src="src/img/preview.png" alt="Tela inicial do sistema de senhas" width="600">
</p>

### Seleção de Atendimento

<p align="center">
  <img src="src/img/emissordesenhas.png" alt="Tela de seleção e emissão de senhas" width="390">
</p>

### Senha Gerada

<p align="center">
  <img src="src/img/senhas.png" alt="Tela de senha gerada" width="390">
</p>

### Comprovante para Impressão

<p align="center">
  <img src="src/img/comprovante.png" alt="Comprovante de atendimento para impressão" width="250">
</p>

## 🛠️ Tecnologias Utilizadas

* HTML5
* CSS3
* JavaScript
* Local Storage
* Git
* GitHub

## 📂 Estrutura do Projeto

```text
src/
├── css/
│   ├── style.css
│   ├── responsivo.css
│   └── print.css
│
├── js/
│   └── index.js
│
└── img/
```

## 💡 Conceitos Aplicados

Durante o desenvolvimento deste projeto, foram aplicados conceitos fundamentais de desenvolvimento Front-end:

* Manipulação do DOM
* Organização e reutilização de funções JavaScript
* Trabalhando com objetos e propriedades
* Persistência de dados no navegador
* Serialização e conversão de dados com JSON.stringify() e JSON.parse()
* Utilização do Local Storage
* Desenvolvimento de interfaces responsivas
* Controle de estado da aplicação
* Impressão de documentos utilizando recursos do navegador

## 🔄 Próximas Implementações

As funcionalidades abaixo estão previstas como possíveis evoluções do projeto:

* 📊 Dashboard administrativo
* 📜 Histórico de senhas emitidas
* 🔐 Área administrativa protegida por senha
* 📢 Painel para chamada de senhas
* 🔊 Reprodução de som durante a chamada
* 🌐 Backend utilizando Node.js
* 🗄️ Integração com banco de dados
