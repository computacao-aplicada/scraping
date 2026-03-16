# Scraping — Material Didático

Projeto didático contendo páginas HTML estáticas para treinamento prático de web scraping.

Objetivo
- Fornecer um mini-site (páginas estáticas com paginação, cards e dados com irregularidades) onde estudantes possam praticar técnicas de raspagem de dados (parsing HTML, navegação entre páginas, tratamento de textos inconsistentes, extração de tabelas e listas).

Conteúdo
- Páginas: `index.html`, `pagina1.html`, `pagina2.html` — exemplos simples com estruturas variadas para treinar seletores CSS, XPath e regras de limpeza.
- Arquivos auxiliares: `robots.txt` (exemplo), imagem e recursos locais para testar downloads e parsing.

Uso e publicação
- Para testar localmente, abra `index.html` no navegador ou sirva o diretório com um servidor HTTP simples. Por exemplo, em Python 3:

```bash
python3 -m http.server 8000
# então abra http://localhost:8000
```

- Este material esta acessível no GitHub Pages (https://computacao-aplicada.github.io/scraping/) ou qualquer host de arquivos estáticos. O projeto é leve e não exige backend.

Aviso sobre dados
- Este repositório é estritamente material didático. Os dados presentes nas páginas foram gerados de forma sintética para fins de ensino.
- Os textos e registros foram criados usando o modelo ChatGPT e não reproduzem dados reais de pessoas ou entidades.

Licença e uso
- Este conteúdo é gratuito para uso educacional e para exercícios de aprendizagem. Sinta-se livre para clonar, adaptar e usar em turmas ou workshops.
- Sugere-se incluir uma referência ao autor do curso/atividade quando reutilizar o material.

Contribuições
- Pull requests com melhorias nas páginas, novos cenários de scraping ou correções são bem-vindos.

Contato
- Para dúvidas sobre o material, abra uma issue no repositório ou entre em contato com o mantenedor do curso.

Arquivo principal
- Veja o material em [README.md](README.md) e abra as páginas HTML no navegador para começar.

