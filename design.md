# Design - Odonto Agenda (Sorriso Ideal)

## Visão Geral
Aplicativo móvel para gerenciamento de agenda de consultório odontológico, desenvolvido para iOS e Android. O app deve ser intuitivo, acessível para usuários com conhecimento técnico limitado e otimizado para uso com uma mão em orientação retrato (9:16).

---

## Paleta de Cores
A identidade visual do app segue uma paleta profissional e acessível, apropriada para um consultório de saúde:

| Elemento | Cor | Uso |
|----------|-----|-----|
| **Primária** | `#0a7ea4` (Azul Teal) | Botões principais, destaques, ícones ativos |
| **Fundo** | `#ffffff` (Branco) / `#151718` (Cinza escuro) | Fundo geral da tela |
| **Superfície** | `#f5f5f5` (Cinza claro) / `#1e2022` (Cinza) | Cards, superfícies elevadas |
| **Texto Principal** | `#11181C` (Cinza escuro) / `#ECEDEE` (Branco) | Texto primário |
| **Texto Secundário** | `#687076` (Cinza médio) / `#9BA1A6` (Cinza claro) | Texto muted, datas, horários |
| **Sucesso** | `#22C55E` (Verde) | Status confirmado, ações bem-sucedidas |
| **Aviso** | `#F59E0B` (Amarelo) | Avisos, consultas próximas |
| **Erro** | `#EF4444` (Vermelho) | Erros, cancelamentos |
| **Borda** | `#E5E7EB` (Cinza) / `#334155` (Cinza escuro) | Divisores, bordas de cards |

---

## Telas Principais

### 1. **Home (Agenda Diária)**
**Localização:** Tab principal (ícone: casa)

**Conteúdo:**
- Cabeçalho com data atual e navegação (anterior/próximo dia)
- Lista de consultas agendadas para o dia
- Cada consulta exibe: horário, nome do paciente, tipo de procedimento, status
- Botão flutuante (FAB) para agendar nova consulta
- Indicadores visuais de status: confirmado (verde), pendente (amarelo), cancelado (vermelho)

**Funcionalidades:**
- Visualizar todas as consultas do dia
- Tocar em uma consulta para ver detalhes
- Deslizar para esquerda/direita para navegar entre dias
- Filtrar por status (opcional)

---

### 2. **Pacientes**
**Localização:** Segunda aba (ícone: pessoas)

**Conteúdo:**
- Lista de todos os pacientes cadastrados
- Busca por nome ou telefone
- Cada item exibe: nome, telefone, data da última consulta
- Botão flutuante para adicionar novo paciente

**Funcionalidades:**
- Buscar paciente por nome
- Tocar em paciente para ver histórico de consultas
- Editar informações do paciente
- Deletar paciente (com confirmação)

---

### 3. **Detalhes da Consulta**
**Localização:** Acessível a partir da Home

**Conteúdo:**
- Nome do paciente
- Data e hora da consulta
- Tipo de procedimento
- Status (confirmado, pendente, cancelado)
- Observações/anotações
- Botões de ação: editar, cancelar, marcar como concluído

**Funcionalidades:**
- Visualizar todos os detalhes
- Editar horário ou procedimento
- Cancelar consulta (com motivo opcional)
- Marcar como concluída

---

### 4. **Novo Agendamento**
**Localização:** Modal/tela acessível via FAB na Home

**Conteúdo:**
- Seletor de paciente (dropdown ou busca)
- Seletor de data
- Seletor de horário (mostra apenas horários disponíveis)
- Tipo de procedimento (dropdown: limpeza, restauração, extração, etc.)
- Campo de observações (opcional)
- Botões: agendar, cancelar

**Funcionalidades:**
- Selecionar paciente existente ou criar novo
- Mostrar apenas horários disponíveis
- Validar conflitos de horário
- Salvar agendamento

---

### 5. **Novo Paciente**
**Localização:** Modal acessível via FAB na aba Pacientes

**Conteúdo:**
- Campo: nome completo
- Campo: data de nascimento
- Campo: telefone
- Campo: email (opcional)
- Campo: endereço (opcional)
- Botões: salvar, cancelar

**Funcionalidades:**
- Validar campos obrigatórios
- Salvar novo paciente
- Voltar para lista de pacientes

---

### 6. **Configurações**
**Localização:** Terceira aba (ícone: engrenagem)

**Conteúdo:**
- Informações do consultório (nome, endereço, telefone)
- Horário de funcionamento (seg-sex, sábado)
- Duração padrão de consultas
- Temas (claro/escuro)
- Sobre o app

**Funcionalidades:**
- Editar informações do consultório
- Definir horário de funcionamento
- Alternar tema
- Ver versão do app

---

## Fluxos de Usuário Principais

### Fluxo 1: Agendar Nova Consulta
1. Usuário abre o app (vê Home com agenda do dia)
2. Toca no botão flutuante (+)
3. Seleciona paciente existente ou cria novo
4. Escolhe data e horário disponível
5. Seleciona tipo de procedimento
6. Toca em "Agendar"
7. Consulta aparece na agenda

### Fluxo 2: Visualizar Histórico de Paciente
1. Usuário vai para aba "Pacientes"
2. Busca ou toca em um paciente
3. Vê lista de todas as consultas desse paciente
4. Pode tocar em uma consulta para ver detalhes

### Fluxo 3: Editar Consulta Agendada
1. Usuário está na Home
2. Toca em uma consulta
3. Toca em "Editar"
4. Modifica horário, procedimento ou observações
5. Toca em "Salvar"
6. Consulta é atualizada

### Fluxo 4: Cancelar Consulta
1. Usuário está vendo detalhes de uma consulta
2. Toca em "Cancelar"
3. Confirma cancelamento (com motivo opcional)
4. Consulta é marcada como cancelada (não deletada)

---

## Componentes Reutilizáveis

| Componente | Descrição |
|-----------|-----------|
| **ConsultationCard** | Card exibindo consulta (horário, paciente, status) |
| **PatientCard** | Card exibindo paciente (nome, telefone, última consulta) |
| **Button** | Botão primário com feedback de pressão |
| **Modal** | Modal para novos agendamentos e pacientes |
| **DatePicker** | Seletor de data |
| **TimePicker** | Seletor de horário |
| **SearchBar** | Barra de busca com ícone |
| **StatusBadge** | Badge mostrando status (confirmado, pendente, cancelado) |
| **EmptyState** | Tela vazia com mensagem e ação sugerida |

---

## Padrões de Interação

### Feedback Visual
- **Pressão de botão:** Escala 0.97 + feedback háptico leve
- **Cards/itens de lista:** Opacidade 0.7 ao pressionar
- **Ícones:** Opacidade 0.6 ao pressionar

### Navegação
- **Abas:** 3 abas principais (Home, Pacientes, Configurações)
- **Modais:** Para ações de criação/edição
- **Navegação de datas:** Setas anterior/próximo na Home

### Validação
- Campos obrigatórios marcados com asterisco (*)
- Mensagens de erro em vermelho abaixo do campo
- Botão desabilitado se formulário inválido

---

## Considerações de Acessibilidade

1. **Tamanho de texto:** Mínimo 14pt para corpo, 18pt para títulos
2. **Contraste:** Razão de contraste mínima 4.5:1 para texto
3. **Toque:** Área mínima de 44x44pt para botões
4. **Descrições:** Todos os ícones com labels ou descrições
5. **Tema escuro:** Suportado automaticamente

---

## Próximos Passos

1. Gerar logo/ícone do app
2. Implementar estrutura de navegação (abas)
3. Desenvolver telas de Home e Pacientes
4. Implementar CRUD de consultas e pacientes
5. Adicionar persistência com SQLite
6. Testes com dados reais
