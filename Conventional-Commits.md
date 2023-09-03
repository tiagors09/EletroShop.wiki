# Conventional Commits

Utilizar um padrão de commit é uma prática recomendada para manter um histórico de commits organizado e significativo em projetos de desenvolvimento de software. Um dos padrões de commit mais populares é o **Conventional Commits**, que promove mensagens de commit consistentes e informativas. Aqui está um exemplo de como você pode estruturar mensagens de commit usando o Conventional Commits:

```
<tipo>(<escopo opcional>): <descrição>

<corpo opcional>

<rodapé opcional>
```

Aqui está uma explicação de cada parte:

- **Tipo:** Indica a natureza do commit. Exemplos comuns de tipos são:
  - `feat`: para novas funcionalidades.
  - `fix`: para correções de bugs.
  - `chore`: para tarefas de manutenção e ajustes técnicos.
  - `docs`: para atualizações na documentação.
  - `style`: para melhorias de formatação, como formatação de código.
  - `refactor`: para refatorações de código.
  - `test`: para adicionar ou modificar testes.

- **Escopo (opcional):** Indica a área ou componente específico do projeto afetado pelo commit.

- **Descrição:** Uma breve descrição do que o commit faz. Deve ser concisa e clara.

- **Corpo (opcional):** Pode conter detalhes adicionais sobre o commit, como justificativas, explicações ou notas importantes. Deve ser separado da descrição por uma linha em branco.

- **Rodapé (opcional):** Pode conter informações relacionadas a problemas ou referências a outros commits, como números de problemas em sistemas de rastreamento de problemas (por exemplo, "Closes #123").

Exemplos de mensagens de commit no padrão Conventional Commits:

- `feat(auth): adiciona autenticação via token JWT`
- `fix(api): corrige erro de análise de JSON`
- `chore(build): atualiza dependências do projeto`
- `docs(readme): adiciona instruções de configuração`

Ao seguir um padrão de commit como o Conventional Commits, é mais fácil entender as mudanças realizadas no código ao navegar pelo histórico de commits. Além disso, muitas ferramentas e serviços de integração contínua (CI/CD) podem aproveitar esse padrão para automatizar tarefas, como a geração automática de changelogs.

É importante que a equipe do projeto concorde sobre o padrão de commit a ser usado e mantenha a consistência ao longo do desenvolvimento.

Usaremos somente tipo e descrição ```<tipo>: <descrição>```