## 📌 1. Visão Geral

Este projeto é uma aplicação front-end desenvolvida para gerar relatórios automáticos utilizando a API do ChatGPT. O usuário fornece informações básicas e o sistema retorna um relatório estruturado, claro e personalizável.

Observações:
No momento a aplicação está fora do ar por falta de créditos na OpenAI, mas as informações e construção da lógica pode ser encontrada no repositorio: https://github.com/RomuloLB28/projeto-relatorio-backend

Imagem: Tela inical da aplicação

<img src="https://github.com/RomuloLB28/gerador-de-relatorio-usando-chatgpt-front/blob/master/src/images/tela_inicial.png" width="700"/>

Imagem2: Exemplo de arquivo anexado para gerar o relatorio

<img src="https://github.com/RomuloLB28/gerador-de-relatorio-usando-chatgpt-front/blob/master/src/images/tela_inicial2.png" width="700" />

Imagem3: Exemplo de credenciais - Email e celular

<img src="https://github.com/RomuloLB28/gerador-de-relatorio-usando-chatgpt-front/blob/master/src/images/tela_inicial3.png" width="700" />

Imagem4: Exemplo do relatorio entregue no email

<img src="https://github.com/RomuloLB28/gerador-de-relatorio-usando-chatgpt-front/blob/master/src/images/tela_email.png" width="700" />


Imagem5: Exemplo do relatorio entregue no WhatsApp

<img src="https://github.com/RomuloLB28/gerador-de-relatorio-usando-chatgpt-front/blob/master/src/images/exemplo_envio_relatorio.jpeg" width="450" />

## 🎯 **2. Objetivos Principais**

Automatizar a criação de relatórios.

Reduzir tempo e esforço em documentos repetitivos.

Fornecer flexibilidade para ajustar texto antes de salvar.

Criar um fluxo simples e intuitivo para qualquer usuário.


## 🧰 **3. Tecnologias Utilizadas**

React

Tailwind CSS

API do ChatGPT

## **📁 4. Estrutura do Projeto**
/app
/components
/services
/styles
/utils

## **🔄 5. Fluxo de Funcionamento**

O usuário anexa o arquivo pdf.

O Usuário preenche o formulário.

O front envia os dados para a API.

A API chama o ChatGPT e retorna o texto gerado.

O relatório é enviado para o email e whatsApp cadastrado na aplicação


## **✨ 6. Funcionalidades Principais**

Geração automática de relatórios.

Preenchimento guiado por campos.

Área de preview e edição.

Botão de copiar texto.

Interface clara e responsiva.


## **🚀 7. Como Rodar o Projeto**
Na IDE abra o terminal e execute
```bash
git clone "https://github.com/RomuloLB28/gerador-de-relatorio-usando-chatgpt-front/"
```
```bash
npm install
```
```bash
npm run start
```

Acesse:
http://localhost:3000


