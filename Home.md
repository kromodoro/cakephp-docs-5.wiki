# Objetivo

- Traduzir para português e atualizar os exemplos de código da documentação oficial do CakePHP 5.x
- Enviar os arquivos atualizados para o repositório oficial

## Metodologia

### Execução

**Docker**

> Build da imagem

```
docker build --no-cache -t cakephp/docs .
```

> Atualização da documentação

```
docker run -it --rm -v $(pwd):/data cakephp/docs make html
```

**PHP**

> Servidor para validação

```
php -S localhost:8020
```

**GIT**

> Padrão de commit

```
[refact]: translated (pt/controllers/components)
```

---

### Validação

- Verificar a tradução com a versão oficial
- Verificar a tradução com a versão 4.x

---

## Status (14/134 arquivos)

Arquivo | Status | Finalizado
-- | -- | --
pt/index.rst | concluído | 27/08/2025
pt/intro.rst | concluído | 28/08/2025
pt/intro/where-to-get-help.rst | concluído | 29/08/2025
pt/intro/conventions.rst | concluído | 30/08/2025
pt/intro/cakephp-folder-structure.rst | concluído | 30/08/2025
pt/quickstart.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/installation.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/database.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/articles-model.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/articles-controller.rst | concluído | 02/09/2025
pt/appendices/5-0-migration-guide.rst | concluído | 02/09/2025
pt/appendices/5-0-upgrade-guide.rst | concluído | 02/09/2025
pt/appendices/migration-guides.rst | concluído | 02/09/2025
pt/plugins.rst | concluído | 02/09/2025
pt/tutorials-and-examples.rst | concluído | 03/09/2025
pt/core-libraries/validation.rst | concluído | 03/09/2025
pt/appendices/phpunit10.rst | concluído | 03/09/2025
pt/appendices/5-2-migration-guide.rst | concluído | 03/09/2025
pt/appendices/5-1-migration-guide.rst | concluído | 03/09/2025
pt/release-policy.rst | concluído | 03/09/2025
