# Trabalho Prático - App Mobile com React Native

Este projeto foi desenvolvido como trabalho prático da disciplina, com o objetivo de criar um aplicativo mobile em React Native que tenha autenticação básica e gerenciamento de dados em lista.

A aplicação foi feita com Expo e possui duas telas principais: uma tela de login e uma tela de dashboard.

## Funcionalidades

### Tela de Login
- Campo de usuário
- Campo de senha
- Botão de login
- Validação de credenciais simuladas

Credenciais para teste:
- **Usuário:** admin
- **Senha:** 123

Se os dados forem informados corretamente, o usuário é redirecionado para o dashboard. Caso contrário, o app exibe uma mensagem de erro.

### Tela de Dashboard
- Campo para digitar um nome ou item
- Botão para adicionar item
- Lista dinâmica utilizando `FlatList`
- Remoção de itens da lista
- Logout para retornar à tela inicial

## Requisitos atendidos

O projeto atende aos seguintes pontos pedidos na atividade:

- Desenvolvimento em **React Native**
- Uso do **Expo**
- Navegação entre telas
- Uso de **FlatList**
- Uso de **useState**
- Login simulado
- Lista com identificador único
- Remoção de itens

## Diferenciais adicionados
Além do básico solicitado, o projeto também conta com:
- Validação para não permitir campos vazios
- Interface estilizada
- Botão de logout

## Tecnologias utilizadas
- React Native
- Expo
- Expo Router
- TypeScript
- FlatList
- useState

## Como executar o projeto

### 1. Clonar o repositório
```bash
git clone https://github.com/danylorpdo/Trabalho-Pratico.git