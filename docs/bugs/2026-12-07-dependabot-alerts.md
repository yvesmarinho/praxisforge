<!-- Criado em: 07/12/2026 11:09 -->
<!-- Modificado em: 07/12/2026 11:09 -->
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
