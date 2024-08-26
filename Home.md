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

# 3.2 Colaboração entre Classes


![2024t drawio](https://github.com/user-attachments/assets/205096e0-a4bc-49be-8553-325659bf78f1)

* ### 3.2.2 Lógica das Responsabilidades
**Classe**: Posse
** Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave
para um usuário.
-Verificar se o usuário(matrícula) existe.
-Criar objeto  usuário 
-Verificar se a chave (código) existe.
-Criar objeto chave