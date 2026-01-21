# Odonto Agenda - Sorriso Ideal

Um aplicativo móvel moderno para gerenciamento de agenda de consultórios odontológicos, desenvolvido como projeto de extensão universitária.

## 🎯 Objetivo

O **Odonto Agenda** é uma solução completa para dentistas e consultórios odontológicos gerenciarem suas agendas de forma eficiente, com funcionalidades para cadastro de pacientes, agendamento de consultas e controle de status.

## ✨ Funcionalidades Principais

- **📅 Agenda Diária**: Visualize todas as consultas do dia com navegação entre datas
- **👥 Gerenciamento de Pacientes**: Cadastre, busque e edite informações de pacientes
- **🔧 Agendamento de Consultas**: Crie, edite e cancele consultas com facilidade
- **📝 Detalhes da Consulta**: Acesse informações completas com opções de edição e cancelamento
- **⚙️ Configurações**: Personalize dados do consultório e horários de funcionamento
- **🌓 Tema Claro/Escuro**: Suporte para modo escuro nativo
- **💾 Persistência Local**: Dados salvos localmente com AsyncStorage

## 🛠️ Stack Tecnológico

- **React Native** com Expo SDK 54
- **TypeScript** para tipagem estática
- **Expo Router** para navegação
- **NativeWind** (Tailwind CSS para React Native)
- **AsyncStorage** para persistência de dados
- **Vitest** para testes unitários

## 📱 Plataformas Suportadas

- iOS (via Expo Go ou build nativo)
- Android (via Expo Go ou build nativo)
- Web (preview)

## 🚀 Como Começar

### Pré-requisitos

- Node.js 18+ e npm/pnpm
- Expo CLI (`npm install -g expo-cli`)
- Conta Expo (opcional, para publicar)

### Instalação

1. Clone o repositório:
```bash
git clone https://github.com/ruanruinas/odonto-agenda-app.git
cd odonto-agenda-app
```

2. Instale as dependências:
```bash
npm install
```

3. Inicie o servidor de desenvolvimento:
```bash
npm run dev
```

4. Abra o app no seu dispositivo:
   - **iOS**: Pressione `i` no terminal
   - **Android**: Pressione `a` no terminal
   - **Web**: Pressione `w` no terminal

### Usando Expo Go

Para testar no seu celular:

1. Baixe o app **Expo Go** na App Store ou Google Play
2. Escaneie o código QR exibido no terminal
3. O app abrirá automaticamente no seu dispositivo

## 📂 Estrutura do Projeto

```
odonto-agenda-app/
├── app/
│   ├── (tabs)/              # Telas com navegação em abas
│   │   ├── index.tsx        # Home - Agenda diária
│   │   ├── patients.tsx     # Pacientes
│   │   └── settings.tsx     # Configurações
│   ├── consultation-details.tsx  # Detalhes da consulta
│   └── _layout.tsx          # Layout raiz
├── components/
│   ├── consultation-card.tsx    # Card de consulta
│   ├── patient-card.tsx         # Card de paciente
│   ├── empty-state.tsx          # Estado vazio
│   ├── floating-action-button.tsx # FAB
│   └── screen-container.tsx     # Container com SafeArea
├── hooks/
│   ├── use-app-state.ts     # Hook de gerenciamento de estado
│   ├── use-colors.ts        # Hook de cores do tema
│   └── use-color-scheme.ts  # Hook de detecção de tema
├── lib/
│   ├── types.ts             # Tipos TypeScript
│   ├── app-context.tsx      # Contexto da aplicação
│   └── utils.ts             # Utilidades
├── assets/
│   └── images/              # Ícones e imagens
├── app.config.ts            # Configuração do Expo
├── tailwind.config.js       # Configuração do Tailwind
└── package.json             # Dependências
```

## 🧪 Testes

Execute os testes com:

```bash
npm test
```

Para rodar testes em modo watch:

```bash
npm test -- --watch
```

Cobertura de testes:
- Estruturas de dados de pacientes e consultas
- Validação de formatos (datas, horários)
- Lógica de filtro e busca
- Transições de status

## 📋 Funcionalidades Implementadas

### Fase 1: Estrutura Base ✅
- [x] Logo e branding do app
- [x] Navegação com 3 abas
- [x] Tema claro/escuro

### Fase 2: Tela Home ✅
- [x] Agenda diária com navegação entre dias
- [x] Listagem de consultas
- [x] Modal para novo agendamento
- [x] Estado vazio

### Fase 3: Tela Pacientes ✅
- [x] Listagem de pacientes
- [x] Busca por nome/telefone
- [x] Modal para novo paciente
- [x] Validação de formulários

### Fase 4: Tela Configurações ✅
- [x] Edição de dados do consultório
- [x] Configuração de horários
- [x] Toggle de tema

### Fase 5: Tela de Detalhes ✅
- [x] Exibição completa de informações
- [x] Edição de consulta
- [x] Cancelamento com confirmação
- [x] Marcação como concluída
- [x] Deleção com confirmação

## 🔄 Próximas Melhorias

- [ ] Seletor de paciente com dropdown no modal de agendamento
- [ ] Validação de conflitos de horário
- [ ] Tela de histórico do paciente
- [ ] Exportação de relatórios
- [ ] Notificações de lembretes
- [ ] Sincronização com backend (opcional)

## 📱 Screenshots

A tela inicial mostra a agenda do dia com opção de navegar entre datas. Cada consulta pode ser tocada para ver detalhes completos, editar ou cancelar.

## 🤝 Contribuindo

Este é um projeto de extensão universitária. Contribuições são bem-vindas! Por favor:

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo LICENSE para detalhes.

## 👨‍💼 Autor

Desenvolvido por **Ruan Ruinas** como projeto de extensão universitária.

## 📞 Suporte

Para dúvidas ou problemas:
- Abra uma [Issue](https://github.com/ruanruinas/odonto-agenda-app/issues)
- Entre em contato pelo GitHub

## 🙏 Agradecimentos

- Expo Team pela excelente documentação
- React Native Community
- Tailwind CSS Team

---

**Desenvolvido com ❤️ para consultórios odontológicos**
