# 05 | TechHelp - Arquitetura proposta

```mermaid
flowchart TD
    U[Colaborador / Técnico] --> F[Front-end web responsivo: HTML CSS JavaScript]
    F <-->|HTTPS / JSON| A[API REST: Flask + Gunicorn atrás de proxy HTTPS]
    A <-->|SQL parametrizado / ORM| B[(PostgreSQL)]
```

| Camada | Tecnologia | Justificativa | IDs |
|---|---|---|---|
| Front-end | HTML, CSS, JavaScript | Interface acessível pelo navegador em diferentes tamanhos | RF01–RF04, RNF01 |
| Back-end | Python, Flask, Gunicorn e proxy HTTPS | Regras de negócio, autenticação/autorização futura e API REST | RF01–RF04, RN01, RN02, RNF02 |
| Banco | PostgreSQL | Estrutura relacional para usuários, categorias e chamados | RF02–RF04 |

Em produção: autenticação, controle de acesso no servidor, validação dos dados, TLS e persistência segura. Na aula: o Canva gera uma simulação de front-end com dados fictícios e estado em memória. Nenhuma dessas tecnologias de servidor será instalada.
