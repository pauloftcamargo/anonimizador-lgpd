# Anonimizador LGPD — UFOP

Aplicação web open-source desenvolvida por um servidor público da Universidade Federal de Ouro Preto (UFOP) para apoiar as rotinas de transparência, proteção de dados pessoais, edição de documentos/PDFs e tratamento de dados de pesquisa científica. A aplicação funciona localmente no navegador, sem necessidade de servidor backend para o processamento dos dados.

## Nota de autoria e finalidade

Ferramenta open-source desenvolvida por um servidor público da UFOP para apoiar o trabalho cotidiano e a adequação às diretrizes de transparência e proteção de dados pessoais.

## Módulos da aplicação

1. **Anonimizador LGPD:**
   - Identificação e tarjamento visual de identificadores diretos e padrões institucionais (como matrícula no formato `AA.S.NNNN`), com suporte ao **perfil adaptado à UFOP** e ao perfil geral.
   - Seleção manual de trechos para tarjamento, alternância interativa de tarjas, selo de classificação, exportação em `.txt`, impressão/salvamento em `.pdf` e relatório de anonimização.
   - Alinhado à LGPD (Lei nº 13.709/2018), aos Enunciados CGU nº 1/2024 e nº 2/2024 e aos guias ANPD/CGU LAI.
2. **Editor de PDFs:**
   - Apoio à conferência de arquivos PDF, registro de critérios/trechos observados e exportação de comprovante de conferência.
3. **Pesquisa Científica e Planilha Simples (CSV):**
   - Tratamento de textos qualitativos, entrevistas e respostas abertas com generalização de datas (`AAAA`, `MM/AAAA` ou supressão) e idades (faixas etárias), além de alerta para combinações de quase-identificadores (como cargo, unidade/setor e recorte temporal).
   - Separação explícita entre **anonimização irreversível** (sem chave de restauração) e **pseudonimização controlada** (sujeita à LGPD).
   - Módulo local para planilhas **CSV** leves a moderadas em UTF-8 (separadores `,` e `;`), com escolha de ação por coluna (`manter`, `remover`, `generalizar`, `id_codigo`), pré-visualização e download do arquivo tratado.

## Acessibilidade e interface

- Brasão oficial da UFOP no cabeçalho (com fallback SVG caso a imagem local em `assets/brasao-ufop.png` não carregue).
- Botão de **alto contraste** e suporte a **VLibras**.
- Identidade visual nas cores bordô e ardósia da UFOP, com exemplos fictícios carregados sob demanda.

## Publicação no GitHub e AWS Amplify

- Como é uma aplicação estática em HTML/CSS/JavaScript puro (`index.html` e ativos estáticos), não exige `package.json` nem etapa de build obrigatória no AWS Amplify.
- Basta manter os arquivos na raiz do repositório `anonimizador-lgpd` no GitHub e conectar o repositório ao AWS Amplify para deploy contínuo.

## Limitações técnicas

- O módulo CSV roda no navegador e é indicado para bases leves a moderadas; bases muito grandes devem ser tratadas em planilha própria ou ferramenta estatística dedicada.
- O navegador não calcula métricas formais de risco estatístico entre colunas (como *k*-anonimato ou *l*-diversidade) e não substitui a revisão humana em relatos qualitativos longos ou situações singulares.

## Licença

Distribuído sob licença aberta (**MIT**). Veja o arquivo `LICENSE` para detalhes.
