# Guia de Manutenção e Contribuição — anonimizador-lgpd

1. **Processamento local:** preserve o funcionamento local no navegador, sem envio silencioso de documentos ou bases de pesquisa para servidores externos.
2. **Arquitetura estática:** evite introduzir dependências de build desnecessárias que quebrem o deploy direto no AWS Amplify a partir do `index.html`.
3. **Separação dos 3 módulos:** mantenha organizados e independentes o `Anonimizador LGPD`, o `Editor de PDFs` e o `Pesquisa Científica e Planilha Simples (CSV)`, preservando a clareza entre anonimização irreversível e pseudonimização.
4. **Segurança e acessibilidade:** utilize `escapeHtml` ao renderizar conteúdos dinâmicos e mantenha os recursos de acessibilidade (alto contraste, VLibras e texto alternativo do brasão da UFOP).
5. **Documentação:** atualize o `README.md` e os arquivos em `docs/` sempre que novos padrões, perfis ou regras forem adicionados.
