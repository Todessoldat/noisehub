# Contribuindo com o NoiseHub

Este guia propõe um fluxo simples para colaborar no projeto sem sobrescrever o trabalho de outros participantes.

## Fluxo recomendado

1. Atualize sua cópia local da branch principal.
2. Crie uma branch específica para a alteração.
3. Faça mudanças pequenas e relacionadas ao objetivo da branch.
4. Teste as páginas afetadas no navegador.
5. Registre as alterações em commits claros.
6. Envie a branch e abra um pull request para revisão antes de integrar à `main`.

```bash
git switch main
git pull origin main
git switch -c docs/nome-da-alteracao
```

Depois de editar e conferir os arquivos:

```bash
git status
git diff
git add caminho/do/arquivo
git commit -m "docs: descreve a alteracao"
git push -u origin docs/nome-da-alteracao
```

Substitua o nome da branch, o arquivo e a mensagem pelos valores correspondentes ao trabalho realizado.

## Convenção de commits

| Prefixo | Quando usar |
| --- | --- |
| `feat:` | Nova funcionalidade. |
| `fix:` | Correção de falha. |
| `docs:` | Documentação. |
| `style:` | Formatação ou estilo visual. |
| `refactor:` | Reorganização interna sem alterar o comportamento previsto. |
| `chore:` | Manutenção do repositório. |

Exemplos: `fix: corrige caminho de imagem da agenda`, `docs: atualiza instrucoes de execucao`.

Prefira mensagens específicas, evite agrupar alterações sem relação entre si e não reescreva o histórico compartilhado da `main`.

## Checklist de revisão

- [ ] As páginas alteradas abrem normalmente no navegador.
- [ ] Os links, imagens e componentes relevantes funcionam.
- [ ] O layout foi conferido em tela grande e em celular, quando aplicável.
- [ ] Não há novos erros no console do navegador.
- [ ] Nenhuma credencial, senha ou dado privado foi incluído.
- [ ] Novos conteúdos e imagens respeitam as permissões de uso aplicáveis.
- [ ] A documentação está alinhada às alterações, se necessário.

## Comunicação

Use as Issues para registrar problemas ou propostas e os pull requests para explicar e revisar alterações. Preserve os créditos e o histórico dos participantes.

Estas orientações não alteram as permissões existentes do repositório.
