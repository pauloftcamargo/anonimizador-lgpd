# Anonimizador LGPD

> **Feita para ajudar na rotina:** Esta ferramenta nasceu da prática diária de um servidor público da **UFOP** com o objetivo simples de poupar tempo e dar mais segurança a quem precisa tarjar, comprimir, organizar documentos ou preparar bases de pesquisa no dia a dia. Por ser um projeto *open source* (código aberto sob **Licença MIT**), qualquer pessoa ou órgão público pode utilizá-la livremente, estudar como funciona, adaptá-la à realidade da sua equipe ou propor melhorias.

![Interface do Anonimizador LGPD](./screenshot.png)

Aplicação web 100% *client-side* (executada localmente no navegador, sem envio de dados a servidores) para identificação, revisão e tarjamento de dados pessoais e dados pessoais sensíveis em documentos, processos administrativos ou judiciais e bases de pesquisa científica, em conformidade com a **LGPD (Lei nº 13.709/2018)**, a **LAI (Lei nº 12.527/2011)** e os **Enunciados CGU nº 1/2024 e nº 2/2024**.

## Principais Funcionalidades

* **Processamento 100% Local:** Toda a leitura, detecção e geração de arquivos ocorre exclusivamente na memória do navegador do usuário. Nenhum documento, texto ou planilha trafega pela rede.
* **Detecção Inteligente com Validação Algorítmica:**
  * **Dados Pessoais (Art. 5º, I):** CPF (com validação de dígitos verificadores), RG, CNH, Título de Eleitor, PIS/PASEP, Passaporte, Reservista, e-mails (com isenção de caixas institucionais de atendimento), telefones, endereços, CEPs, dados bancários/PIX, datas de nascimento, placas de veículos, coordenadas geográficas e identificação contextual de nomes próprios.
  * **Dados Pessoais Sensíveis (Art. 5º, II):** Cartão Nacional de Saúde (CNS com dígito verificador), códigos CID-10, termos clínicos/laudos médicos, filiação sindical, biometria e dados religiosos/raciais.
  * **Identificadores Processuais:** OAB, números de processo CNJ e SEI, além de códigos verificadores e CRC de assinaturas eletrônicas.
* **Quatro Técnicas de Tratamento:**
  1. **Tags Semânticas Irreversíveis** (`[CPF_1]`, `[NOME_1]`) — preserva a coesão da leitura sem chave de reversão (Art. 12 da LGPD).
  2. **Tarjamento / Supressão Visual** (`████████`) — aplica tarjas pretas reais no texto e no PDF exportado.
  3. **Mascaramento Parcial** (`***.456.789-**`, `J. S.`) — generalização controlada.
  4. **Pseudonimização com Chave De-Para** — gera tabela de correspondência protegida por criptografia **AES-256-GCM (PBKDF2-SHA256)** no navegador, com ferramenta integrada de restauração local.
* **Suporte a PDF com Preservação de Layout e Tarjamento Visual Manual:**
  * Extrai texto de arquivos `.pdf` localmente, aplica tarjas sobre as ocorrências detectadas mantendo a diagramação original e oferece um **editor visual de tarjas** para ocultar manualmente assinaturas, selos ou áreas digitalizadas.
* **Estúdio PDF & Imagens (100% Local):**
  * Compressão de PDFs pesados para protocolo, junção, divisão, rotação e reordenação de páginas, além de compressão, tarjamento manual e conversão de imagens em PDF único.
* **Módulo de Pesquisa Científica & Planilha Simples (CSV):**
  * Tratamento de textos qualitativos, entrevistas e respostas abertas com generalização de datas (`AAAA`, `MM/AAAA` ou supressão) e idades (faixas etárias), além de alerta para combinações de quase-identificadores (como cargo, unidade/setor e recorte temporal).
  * Separação explícita entre **anonimização irreversível** (sem chave de restauração, Art. 12 da LGPD) e **pseudonimização** (sujeita à LGPD, Art. 13, § 4º).
  * Processamento local de planilhas **CSV** leves a moderadas em UTF-8 (separadores `,` e `;`), com escolha de ação por coluna (manter, suprimir, generalizar ou substituir por código `PART_NNN`), pré-visualização e relatório metodológico.
* **Relatório de Auditoria LGPD / CGU:** Gera arquivo `.json` com a classificação de acesso (Público ou Restrito), contagem por categoria e fundamentação nos Enunciados CGU nº 1/2024 e nº 2/2024, sem armazenar os dados originais.
* **Perfil Institucional Opcional (UFOP):** Permite ativar sob demanda regras específicas de matrícula discente (`AA.S.NNNN`), exemplos e identidade visual institucional, mantendo o modo neutro ativado por padrão.
* **Acessibilidade:** Navegação por teclado, ajuste de fonte e alto contraste (eMAG) e integração com **VLibras**.

## Como Usar

1. **Acesso Online:** Abra a aplicação publicada via navegador moderno (Chrome, Edge, Firefox ou Safari).
2. **Uso Offline:** Baixe o arquivo `index.html` e abra-o diretamente em qualquer computador (as bibliotecas auxiliares de PDF e ícones requerem conexão apenas na primeira carga se não estiverem em cache).
3. **Fluxo de Trabalho:**
   * **Anonimizador LGPD:** cole o texto do documento ou clique em **Abrir Arquivo (`.pdf`, `.txt`, `.md`, `.csv`)**, revise os itens destacados (clicando para ignorar/reativar ou selecionando trechos manuais), use **Tarjar PDF Visualmente** se necessário e exporte via **Copiar Resultado**, **Baixar .TXT**, **Baixar .PDF** ou **Relatório LGPD**.
   * **Estúdio PDF & Imagens:** utilize a segunda aba para comprimir PDFs, juntar/dividir/girar páginas ou tarjar e converter imagens em PDF.
   * **Pesquisa Científica & CSV:** utilize a terceira aba para tratar relatos qualitativos ou carregar um arquivo `.csv` leve/moderado, configurar o tratamento por coluna e baixar o CSV tratado junto ao relatório metodológico.

## Arquitetura, Segurança e Limitações Técnicas

* **Zero Backend:** Aplicação estática composta por um único arquivo `index.html`.
* **Criptografia Nativa:** Utiliza a `Web Crypto API` do navegador (`PBKDF2` com 100.000 iterações + `AES-GCM` 256 bits) para proteger chaves de pseudonimização.
* **Limitações Técnicas:**
  * O módulo CSV roda inteiramente no navegador e é indicado para bases leves a moderadas; bases muito extensas (dezenas de milhares de linhas) devem ser tratadas em planilha própria ou ferramenta estatística dedicada.
  * A aplicação não calcula métricas formais de risco estatístico entre colunas (como *k*-anonimato ou *l*-diversidade) e não substitui a revisão humana final em documentos sensíveis, entrevistas longas ou combinações de quase-identificadores antes de sua publicação ou concessão de acesso externo.

## Licença e Propriedade Intelectual

O código-fonte deste software está licenciado sob a **Licença MIT** — consulte o arquivo `LICENSE` para mais detalhes.

> **Aviso sobre Marcas e Símbolos Institucionais:** A Licença MIT aplica-se exclusivamente ao código-fonte original deste repositório. Brasões, nomes oficiais e identidades visuais de instituições públicas eventualmente referenciados no modo opcional pertencem aos respectivos órgãos e não são abrangidos pela licença de software livre.