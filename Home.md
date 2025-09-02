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

## Status (4/134 arquivos)

Arquivo | Status | Finalizado
-- | -- | --
pt/index | concluído | 27/08/2025
pt/intro | concluído | 28/08/2025
pt/intro/where-to-get-help | concluído | 29/08/2025
pt/intro/conventions | concluído | 30/08/2025
pt/intro/cakephp-folder-structure | concluído | 30/08/2025
pt/quickstart.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/installation.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/database.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/articles-model.rst | concluído | 30/08/2025
pt/tutorials-and-examples/cms/articles-controller.rst | concluído | 02/09/2025
pt/appendices/5-0-migration-guide.rst | concluído | 02/09/2025
pt/appendices/5-0-upgrade-guide.rst | concluído | 02/09/2025
pt/appendices/migration-guides.rst | concluído | 02/09/2025
pt/plugins.rst | concluído | 02/09/2025
