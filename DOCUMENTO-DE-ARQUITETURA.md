# 1. # INTRODUÇÃO
## 1.1 FINALIDADE
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Controle das Chaves, desenvolvido nas disciplinas de Análise e Projeto de Sistemas, que possui como cliente principal a diretoria da escola.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2.1 Atores de Casos de Uso
|Ator	| Descrição|
|-------|----------|
USUÁRIO |ALUNOS E TERCEIRIZADOS
SERVIDOR|DOCENTES E TÉCNICOS ADMINISTRATIVOS
VIGILANTE|O RESPONSÁVEL POR CONSULTAR A POSSE DAS CHAVES












# 2.2 Descrições de Casos de Uso
|casos de uso|Descrição|
|------------|---------|
 |- TRANSFERIR POSSE DAS CHAVES|CADASTRAR A POSSE DAS CHAVES PARA O USUÁRIO.
 |- SOLICITAR AUTORIZAÇÃO|	SOLICITAR UMA AUTORIZAÇÃO PARA PEGAR UMA CHAVE.
 |- CONSULTAR A POSSE DAS CHAVES|	IDENTIFICAR QUAL USUÁRIO ESTÁ COM O USO DAS CHAVES.
 |- AUTORIZAR A POSSE DAS CHAVES |SOLICITAR UMA REQUISIÇÃO DAS POSSES DAS CHAVES .
 | - MANTER CHAVE|	CADASTRAR,EDITAR,REMOVER E ATUALIZAR.
 |- RETIRAR A POSSE DAS CHAVES| COM O CADASTRO FINALIZADO,FAZER O REGISTRO DE RETIRADA.
#  3.visão lógica
![nivia drawio](https://github.com/user-attachments/assets/22c8cd15-a86a-48c9-b4e0-47e1036792cc)
## 3.1 Classe
## colaboração entre classes
* O objetivo deste tópico é apresentar as principais colaboração entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC
![Captura de tela 2024-08-26 164256](https://github.com/user-attachments/assets/a37c5dab-b959-4aa7-8c5d-3b890c0f6ab4)

### 3.2.2 Lógica das Responsabilidades
**Classe:** Posse
**Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave 
para um usuário.
- Verificar se o usuário(matrícula)existe.
- Criar objeto usuário 
- Verificar se a chave(código)existe.
- Criar objeto chave
- Verificar se a chave está disponível
- Verificar se o usuário tem autorização
- Validar o usuário com senha
- Add data de entrega da chave.
- Mudar a Chave para indisponível.

**Responsabilidade:** retirar() - Retirar a posse de uma chave de um
 usuário.
- Verificar se a chave (código) existe.
- Add data e hora da devolução da chave. 
- Mudar status do sistema (chave disponível).

**Responsabilidade**: pesquisar() - pesquisar a posse da chave.
- Se uma chave for informada, verificar se a chave existe
- Exibir os dados de usuário que está com a chave
- Caso contrário, se um usuário for informado, verificar se este usuário
existe
- Exibir os dados da chave que está de posse do usuário.

**Responsabilidade:**  emAberto() - Listar todas as chaves não devolvidas.
- Filtrar as posses que não tem data de devolução registrados.
- Retorna as posses que estão em aberto.

**Responsabilidade:** notificacao() - Gerar notificação para todos os usuários 
que não devolveram as chaves.
- Verificar todos os usuários com as posse em aberto
- Analisar a data limite de entrega
- notificação(email,whatsapp,sms) para os usuários que está proximo ou com o limite finalizado
**Responsabilidade:**  transferir() - Transferir a posse de uma chave para outro usuário.
- certificar-se de que a chave esta sob posse de um usuário
- Alterar a posse da chave para um novo usuário
- transferência de informações mutuas entre o usuário (está com a chave) e o usuário
 que ira receber a posse.

