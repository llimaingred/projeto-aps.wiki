# 1. Introdução
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento da solução Projeto Keys.
## 1.2 Escopo do Projeto
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento da entrega e posse das chaves em uma instituição de ensino.
##  # 2. Visão dos Casos de Uso

![Diagrama sem nome drawio](https://github.com/llimaingred/projeto-aps/assets/164083160/4335705c-80b2-4bb7-97eb-def1e805caf9)

## 2.1 Atores do casos de Uso
|Ator|Descrição|
|-----|---------|
|Servidor|É o perfil comum de acesso ao sistema: alunos e terceirizados.|
|Vigilante|Perfil responsável por gerenciar posso das chaves.|# ## 
|Usuario|perfil que recebe a autorização para pegar a chave.| 

## 3.2 Colaboração entre Classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

## 3.2.1 Cartão 
![Captura de tela de 2024-08-26 16-57-46](https://github.com/user-attachments/assets/cf28da57-0d91-4682-a6d8-c1a32fc38b27)

| Responder| Encaminhar|
|----------|------------|


![2024t drawio](https://github.com/user-attachments/assets/205096e0-a4bc-49be-8553-325659bf78f1)

* ### 3.2.2 Lógica das Responsabilidades
**Classe**: Posse
** Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave
para um usuário.
-Verificar se o usuário(matrícula) existe.
-Criar objeto  usuário 
-Verificar se a chave (código) existe.
-Criar objeto chave
-Verificar se a chave está disponível
-Verificar se o usuário tem autorização.
-Add data de entrega da chave.
-Mudar a chave para indisponível.

**Resposabilidade**: devolver()- Retirar a posse da chave de um usuário.
-