## **Documentação do Projeto**
+ **Por que a documentação de um projeto também deve ter controle de versão?**

O versionamento da documentação traz benefícios como consultar o histórico de mudança, a possibilidade de restaurar versões anteriores, cooperação entre equipe e permitir consultas dos gerentes do projeto.

# Documentação do Projeto: Sistema Hospitalar

## 1. Descrição Funcional

### Objetivo do Projeto
O sistema hospitalar visa oferecer uma plataforma para a gestão de pacientes, médicos, agendamentos de consultas, controle de medicamentos e registros médicos. O sistema será acessível por usuários médicos e administrativos, com segurança e eficiência para lidar com informações sensíveis de saúde.

### Requisitos Principais
- O sistema deve possibilitar o cadastro e a gestão de pacientes e médicos.
- O sistema deve permitir a marcação e visualização de consultas médicas.
- O sistema deve garantir a privacidade dos dados dos pacientes, com autenticação segura.
- O sistema deve fornecer relatórios e notificações.

---

## 2. Estrutura do Sistema

### Módulos do Sistema
Cada módulo possui funcionalidades específicas que interagem com outros módulos para formar o sistema completo. Abaixo estão os módulos principais do sistema hospitalar:

#### 2.1 Módulo de Cadastro de Pacientes
Responsável pelo cadastro, edição e consulta das informações dos pacientes, incluindo dados pessoais e históricos médicos.

- **Funções principais**:
  - Cadastro de novos pacientes.
  - Edição de informações de pacientes.
  - Visualização do histórico médico de pacientes.

#### 2.2 Módulo de Cadastro de Médicos
Gerencia os registros de médicos, suas especialidades e informações de contato.

- **Funções principais**:
  - Cadastro de médicos no sistema.
  - Atribuição de especialidades aos médicos.
  - Consulta de informações de médicos.

#### 2.3 Módulo de Agendamento de Consultas
Permite a marcação, visualização e alteração de consultas entre pacientes e médicos.

- **Funções principais**:
  - Marcação de consultas para pacientes.
  - Exibição de horários disponíveis para médicos.
  - Notificações sobre consultas agendadas.

#### 2.4 Módulo de Prescrição de Medicamentos
Controla a prescrição e o controle de medicamentos para os pacientes.

- **Funções principais**:
  - Cadastro e controle de medicamentos prescritos.
  - Acompanhamento do estoque de medicamentos.

#### 2.5 Módulo de Relatórios e Notificações
Gera relatórios sobre os dados do sistema, como quantidade de consultas realizadas, e envia notificações para os usuários.

- **Funções principais**:
  - Geração de relatórios médicos.
  - Envio de notificações de consultas e alertas.

---

## 3. Descrição Técnica de Cada Módulo

### 3.1 Módulo de Cadastro de Pacientes
- **Tecnologias utilizadas**: Frontend em React.js, Backend em Node.js, banco de dados em MongoDB.
- **Interfaces**: Página de cadastro de paciente, formulário de edição, consulta rápida.
- **Requisitos**: O sistema deve ser capaz de armazenar informações como nome, data de nascimento, endereço e histórico médico.

### 3.2 Módulo de Agendamento de Consultas
- **Tecnologias utilizadas**: Frontend em React.js, Backend em Node.js, banco de dados em MySQL.
- **Interfaces**: Interface de visualização de agenda, botão para agendar consulta, página de confirmação de consulta.
- **Requisitos**: O sistema deve garantir que não haja sobreposição de consultas no mesmo horário para o mesmo médico.

### 3.3 Módulo de Relatórios e Notificações
- **Tecnologias utilizadas**: Backend em Node.js, serviço de notificações via Firebase.
- **Interfaces**: Tela de geração de relatórios, painel de notificações.
- **Requisitos**: O sistema deve permitir a criação de relatórios sobre o número de pacientes atendidos e enviar notificações para médicos e pacientes sobre as consultas.

---

## 4. Fluxos de Trabalho

### 4.1 Fluxo de Cadastro de Paciente
1. O usuário (administrador) acessa a página de cadastro de paciente.
2. Preenche o formulário com as informações solicitadas.
3. O sistema valida os dados e salva no banco de dados.
4. O paciente é cadastrado no sistema e pode ser consultado posteriormente.

### 4.2 Fluxo de Agendamento de Consulta
1. O paciente acessa o sistema e seleciona a opção de agendar consulta.
2. O paciente escolhe o médico e o horário disponível.
3. O sistema valida o agendamento e envia uma notificação de confirmação para o paciente e médico.

