# zend-posgraduacao

Trabalho do curso de Pós-Graduação em Desenvolvimento Web e Dispositivos Móveis (2020): aplicação MVC em Zend Framework 3 com CRUD de **solicitantes** e **assuntos** (sistema de atendimento), sobre o skeleton application do Zend.

## Stack

- PHP ^5.6 || ^7.0 (Dockerfile usa `php:7.0-apache`)
- Zend Framework MVC 3 (`zend-mvc`, `zend-db`, `zend-cache`, `zend-session`, `zend-log` etc. via Composer)
- Views `.phtml` com Bootstrap (assets em `public/`)
- PHPUnit (teste do `IndexController`), PHPCS

## Como rodar (ambiente original)

```bash
composer install
composer run --timeout 0 serve   # http://localhost:8080
# ou, com Docker:
docker compose up                # http://localhost:8080 (formato antigo de compose)
```

É preciso configurar o banco em `config/autoload/local.php` (a partir de `local.php.dist`, sem versionar credenciais) — os models usam `zend-db` (TableGateway) nas tabelas de solicitante/assunto. Não há migrations/seed neste repo; o schema precisa ser criado à parte.

## Rotas

| Rota | Controller | Ações |
| --- | --- | --- |
| `/` | `IndexController` | index |
| `/solicitante[/:action[/:cpf]]` | `SolicitanteController` | index, editar, gravar, excluir |
| `/assunto[/:action[/:codigo]]` | `AssuntoController` | index, editar, gravar, excluir |
| `/application[/:action]` | `IndexController` | index |

## Estrutura

```
config/                  # application.config.php, modules.config.php, autoload/
module/Application/
  config/module.config.php   # rotas, controllers, factories
  src/Controller/            # Index, Solicitante, Assunto (+ factories)
  src/Model/                 # Solicitante/Assunto + Table/TableFactory (zend-db)
  view/                      # .phtml (layout, solicitante/, assunto/, error/)
  test/Controller/IndexControllerTest.php
public/                  # index.php, css/js/img (Bootstrap)
Dockerfile, docker-compose.yml, Vagrantfile
```

## Scripts (Composer)

| Script | O que faz |
| --- | --- |
| `composer serve` | Servidor embutido do PHP em :8080 |
| `composer test` | PHPUnit |
| `composer cs-check` / `cs-fix` | PHPCS / PHPCBF |
| `composer development-enable/disable/status` | Modo de desenvolvimento (zf-development-mode) |

## Status e plano de atualização

Projeto de estudo parado desde 2020. **Dependências não foram atualizadas nesta revisão (2026-12-21)**: não há PHP/Composer no ambiente de revisão, e o Zend Framework foi descontinuado em favor do **Laminas** — atualizar exige migração, não só bump de versão. Plano documentado:

1. Subir PHP para uma versão suportada (8.x) em ambiente com Composer; trocar `zendframework/*` pelos equivalentes `laminas/*` (`laminas-mvc`, `laminas-db`, `laminas-cache` etc.) e `zfcampus/zf-development-mode` por `laminas/laminas-development-mode`.
2. Ajustar namespaces `Zend\` -> `Laminas\` em `module/`, `config/` e testes; atualizar PHPUnit para versão compatível com o PHP escolhido.
3. Atualizar Dockerfile (`php:7.0-apache` -> imagem PHP atual), `docker-compose.yml` para o formato Compose atual e revisar o Vagrantfile (provavelmente descartável).
4. Recriar o schema do banco (solicitante/assunto) e validar CRUD + `composer test` antes de considerar o update concluído.

Até lá, trate o repo como referência histórica: não exponha esta aplicação na internet (PHP 7.0 e ZF3 sem correções de segurança).
