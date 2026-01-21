# Guia de Contribuição

Obrigado por se interessar em contribuir para o **Odonto Agenda**! Este documento fornece diretrizes e instruções para contribuir com o projeto.

## 🤝 Como Contribuir

### Reportando Bugs

Se você encontrou um bug, por favor abra uma [Issue](https://github.com/ruanruinas/odonto-agenda-app/issues) com:

- Uma descrição clara do problema
- Passos para reproduzir o bug
- Comportamento esperado vs. comportamento atual
- Screenshots ou vídeos (se aplicável)
- Ambiente (versão do Node, SO, etc.)

### Sugerindo Melhorias

Para sugerir uma melhoria:

1. Abra uma [Issue](https://github.com/ruanruinas/odonto-agenda-app/issues) com o label `enhancement`
2. Descreva a melhoria proposta
3. Explique por que seria útil
4. Liste exemplos de como seria implementado

### Enviando Pull Requests

1. **Fork o repositório**
   ```bash
   git clone https://github.com/ruanruinas/odonto-agenda-app.git
   cd odonto-agenda-app
   ```

2. **Crie uma branch para sua feature**
   ```bash
   git checkout -b feature/sua-feature
   ```

3. **Instale as dependências**
   ```bash
   npm install
   ```

4. **Faça suas mudanças**
   - Siga o estilo de código existente
   - Adicione testes para novas funcionalidades
   - Atualize a documentação se necessário

5. **Execute os testes**
   ```bash
   npm test
   ```

6. **Commit suas mudanças**
   ```bash
   git commit -m 'Add: descrição clara da sua mudança'
   ```

7. **Push para a branch**
   ```bash
   git push origin feature/sua-feature
   ```

8. **Abra um Pull Request**
   - Descreva as mudanças claramente
   - Referencie qualquer Issue relacionada
   - Inclua screenshots se forem mudanças visuais

## 📝 Convenções de Código

### Nomes de Branches

- `feature/nome-da-feature` - Para novas funcionalidades
- `fix/nome-do-bug` - Para correções de bugs
- `docs/nome-da-doc` - Para atualizações de documentação
- `refactor/nome-da-refatoracao` - Para refatorações

### Mensagens de Commit

Use o padrão:
```
<tipo>: <descrição curta>

<descrição detalhada (opcional)>
```

Tipos:
- `feat:` - Nova funcionalidade
- `fix:` - Correção de bug
- `docs:` - Mudanças na documentação
- `style:` - Formatação, sem mudanças lógicas
- `refactor:` - Refatoração de código
- `test:` - Adição ou atualização de testes
- `chore:` - Atualizações de dependências, etc.

Exemplo:
```
feat: adicionar validação de conflitos de horário

- Verifica se já existe consulta no mesmo horário
- Alerta o usuário com opções de horários alternativos
- Adiciona testes para validação
```

### Estilo de Código

- Use **TypeScript** para type safety
- Siga o padrão **Prettier** (execute `npm run format`)
- Use **ESLint** (execute `npm run lint`)
- Componentes React em **PascalCase**
- Funções e variáveis em **camelCase**
- Constantes em **UPPER_SNAKE_CASE**

## 🧪 Testes

- Escreva testes para novas funcionalidades
- Mantenha a cobertura de testes acima de 80%
- Use **Vitest** para testes unitários

```bash
# Rodar testes
npm test

# Rodar testes em modo watch
npm test -- --watch

# Gerar relatório de cobertura
npm test -- --coverage
```

## 📚 Documentação

- Atualize o README.md se adicionar novas funcionalidades
- Documente componentes complexos com comentários
- Mantenha a documentação atualizada com as mudanças

## 🔍 Processo de Review

1. Seu PR será revisado por pelo menos um mantenedor
2. Mudanças podem ser solicitadas
3. Após aprovação, seu PR será mergeado
4. Seu nome será adicionado à lista de contribuidores

## ⚠️ Código de Conduta

Por favor, seja respeitoso e construtivo em todas as interações. Comportamento abusivo não será tolerado.

## 📞 Dúvidas?

Se tiver dúvidas, abra uma [Discussion](https://github.com/ruanruinas/odonto-agenda-app/discussions) ou entre em contato.

---

Obrigado por contribuir! 🎉
