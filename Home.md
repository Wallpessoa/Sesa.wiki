# Sistema de Entrada e Saída de Alunos (SESA)

**Data:** 20 de Novembro de 2024  
**Local:** Angical do Piauí  

## 1. Descrição Geral

O SESA é uma solução para registrar e monitorar a entrada e saída de alunos em uma instituição educacional. Ele utiliza QR codes para facilitar o registro, integra uma interface web para consulta e geração de relatórios, além de enviar notificações aos responsáveis em casos específicos.

---

## 2. Escopo do Projeto

### Objetivo do Sistema
Prover segurança e controle na gestão de frequência dos alunos.

### Principais Funcionalidades

- **Registro de Entrada/Saída**
  - Captura automática de dados de entrada e saída por QR code.
  - Interface para visualização das entradas e saídas em tempo real, com filtros.
- **Relatórios**
  - Geração de relatórios de frequência diária, semanal e mensal.
- **Notificações**
  - Envio de alertas aos responsáveis caso um aluno falhe em registrar a entrada.
- **Autenticação de Usuários**
  - Sistema de login e níveis de acesso:
    - Aluno (Matrícula e senha)
    - Professor (Registro e senha)
    - Servidor (Registro e senha)

---

## 3. Especificação dos Requisitos

### Requisitos Funcionais

1. **Cadastro de Usuários (RF.1)**  
   - **Descrição:** Apenas o administrador pode cadastrar novos usuários.  
   - **Entrada:** Matrícula/Registro, Nome e Senha.  
   - **Saída:** Mensagem de confirmação ou erro.  

2. **Registro de Entrada/Saída de Alunos (RF.2)**  
   - **Descrição:** Alunos registram entrada e saída através de QR code.  
   - **Entrada:** QR Code do aluno.  
   - **Processo:** Registro de entrada/saída e atualização do banco de dados.  
   - **Saída:** Confirmação do registro.  

3. **Geração de Relatórios (RF.3)**  
   - **Descrição:** Sistema gera relatórios de frequência.  
   - **Entrada:** Intervalo de data, turma ou horário.  
   - **Saída:** Relatório em formato PDF ou Excel.  

4. **Envio de Notificações (RF.4)**  
   - **Descrição:** Sistema notifica responsáveis quando um aluno não registra entrada.  
   - **Entrada:** Dados do aluno.  
   - **Saída:** Notificação via aplicativo ou e-mail.  

### Requisitos Não Funcionais

1. **Plataforma Compatível (RNF.1)**  
   - O sistema deve operar em plataforma Android e web.  

2. **Tecnologia Backend e Banco de Dados (RNF.2)**  
   - **Backend:** Django (Python).  
   - **Banco de Dados:** MySQL.  

3. **Confiabilidade e Segurança (RNF.3)**  
   - Sistema deverá ter autenticação segura e garantir a integridade dos dados.  

---

## 4. Arquitetura do Sistema

- **Frontend:** HTML, CSS, JavaScript.  
- **Backend:** Django para o desenvolvimento da API REST e lógica de negócio.  
- **Banco de Dados:** MySQL.  
- **Diagramação e Prototipação:** Draw.io para diagramas e Figma para protótipos.  
- **Documentação:** GitHub.

---

## 5. Diagrama de Caso de Uso

Os principais atores do sistema são:  
- **Alunos:** Registrar entradas e saídas.  
- **Professores:** Consultar frequência dos alunos.  
- **Servidores:** Gerenciar sistema, gerar relatórios.  

---

## 6. Fluxo de Trabalho e Implementação

1. **Cadastro Inicial**  
   - Implementação do cadastro de usuários, com perfis de acesso (Aluno, Professor, Servidor).  

2. **Funcionalidade de Registro por QR Code**  
   - Desenvolvimento de API para ler e registrar QR code.  

3. **Relatórios e Visualizações**  
   - Desenvolvimento da interface de relatórios com opções de filtro e exportação.  

4. **Notificações e Alertas**  
   - Implementação de lógica de envio de notificação via API.  

5. **Testes e Integração**  
   - Testes de funcionalidade e integração com o banco de dados e segurança.  

---

## 7. Conclusão

Este projeto é uma iniciativa para melhorar a segurança e a eficiência no monitoramento de frequência escolar, facilitando a gestão para a administração e oferecendo mais segurança aos responsáveis.

