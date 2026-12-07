<!-- Criado em: 07/12/2026 11:09 -->
<!-- Modificado em: 07/12/2026 12:22 -->
# Bug: dependências com vulnerabilidades conhecidas (Dependabot)

- **Origem**: 56 alertas Dependabot abertos em 07/12/2026.
- **Correção**: atualização apenas dos pacotes vulneráveis para a primeira versão corrigida
  (ou mais recente compatível), sem mudar o restante do lockfile/manifesto.

| Pacote | Versão mínima corrigida | Manifesto |
|---|---|---|
| `Authlib` | >=1.9.1 | `uv.lock` |
| `authlib` | >=1.9.0 | `uv.lock` |
| `certifi` | >=2026.10.18 | `uv.lock` |
| `filelock` | >=4.2.1 | `uv.lock` |
| `joserfc` | >=1.7.6 | `uv.lock` |
| `nltk` | >=3.10.4 | `uv.lock` |

- **Verificação**: lint/testes/build rodados antes e depois da atualização; nenhuma
  regressão introduzida (falhas pré-existentes, se houver, idênticas nos dois casos).

## Complemento — falha do job "Security (bandit + safety)" no CI

- **Sintoma**: `make security` saía com `Error 64`; o `safety check` reprovava
  `pydantic` 2.13.5 (SFTY-20261029-23230) e `filelock` 3.32.7 (13 avisos).
- **Correção**: `pydantic` atualizado para 2.14.4 no `uv.lock`.
- **Pendente**: `filelock` só entra como dependência do próprio `safety` (3.8.1),
  que limita a versão abaixo da corrigida; `safety check` também está
  descontinuado. Resolver exige trocar o scanner (ex.: `pip-audit`) ou ignorar
  os IDs numa policy do safety — decisão do mantenedor.
