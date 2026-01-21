# Odonto Agenda - TODO

## Fase 1: Estrutura Base e Navegação
- [x] Gerar logo/ícone do app (branding)
- [x] Atualizar app.config.ts com nome e logo
- [x] Configurar navegação com 3 abas (Home, Pacientes, Configurações)
- [x] Criar componente ScreenContainer para todas as telas
- [x] Implementar tema claro/escuro

## Fase 2: Tela Home (Agenda Diária)
- [x] Criar layout da Home com cabeçalho de data
- [x] Implementar navegação entre dias (anterior/próximo)
- [x] Criar componente ConsultationCard
- [x] Listar consultas do dia
- [x] Implementar StatusBadge (confirmado, pendente, cancelado)
- [x] Criar botão flutuante (FAB) para novo agendamento
- [x] Adicionar tela vazia quando não há consultas

## Fase 3: Tela Pacientes
- [x] Criar layout da aba Pacientes
- [x] Criar componente PatientCard
- [x] Listar todos os pacientes
- [x] Implementar busca por nome/telefone
- [x] Criar botão flutuante para novo paciente
- [x] Adicionar tela vazia quando não há pacientes

## Fase 4: Tela Configurações
- [x] Criar layout da aba Configurações
- [x] Campos: nome do consultório, endereço, telefone
- [x] Campos: horário de funcionamento (seg-sex, sábado)
- [x] Campo: duração padrão de consultas
- [x] Toggle para tema claro/escuro
- [x] Seção "Sobre o app"

## Fase 5: Modais e Formulários
- [x] Criar modal para novo agendamento
- [ ] Implementar seletor de paciente (dropdown/busca)
- [ ] Implementar DatePicker para seleção de data
- [ ] Implementar TimePicker para seleção de horário
- [x] Criar modal para novo paciente
- [x] Validação de formulários

## Fase 6: Banco de Dados (AsyncStorage)
- [x] Criar schema de pacientes (id, nome, data_nasc, telefone, email, endereço)
- [x] Criar schema de consultas (id, paciente_id, data, hora, procedimento, status, observações)
- [x] Implementar funções CRUD para pacientes
- [x] Implementar funções CRUD para consultas
- [x] Persistência com AsyncStorage

## Fase 7: Funcionalidades Principais
- [x] Agendar nova consulta (validação básica)
- [ ] Validar conflitos de horário
- [ ] Visualizar detalhes da consulta
- [ ] Editar consulta agendada
- [ ] Cancelar consulta
- [ ] Marcar consulta como concluída
- [ ] Visualizar histórico de paciente
- [ ] Editar informações do paciente
- [ ] Deletar paciente (com confirmação)

## Fase 8: Testes e Ajustes
- [ ] Testar fluxo de agendamento completo
- [ ] Testar navegação entre telas
- [ ] Testar persistência de dados
- [ ] Testar tema escuro
- [ ] Testar em dispositivo Android real
- [ ] Ajustes de UI/UX baseado em testes

## Fase 9: Documentação e Entrega
- [ ] Documentar funcionalidades do app
- [ ] Criar guia de uso para colaboradores
- [ ] Preparar evidências (screenshots, vídeos)
- [ ] Gerar relatório final do projeto

## Fase 7.5: Tela de Detalhes da Consulta
- [x] Criar tela de detalhes com informações completas
- [x] Implementar botão para editar consulta
- [x] Implementar botão para cancelar consulta
- [x] Implementar modal de edição
- [x] Implementar confirmação de cancelamento
- [x] Atualizar Home para navegar para detalhes ao tocar em consulta
