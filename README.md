# Anonimizador LGPD

> **Feita para ajudar na rotina:** Esta ferramenta nasceu da prática diária de um servidor público da **UFOP** com o objetivo simples de poupar tempo e dar mais segurança a quem precisa tarjar ou anonimizar documentos no dia a dia. Por ser um projeto *open source* (código aberto sob **Licença MIT**), qualquer pessoa ou órgão público pode utilizá-la livremente, estudar como funciona, adaptá-la à realidade da sua equipe ou propor melhorias.

![Interface do Anonimizador LGPD](./screenshot.png)

Aplicação web 100% *client-side* (executada localmente no navegador, sem envio de dados a servidores) para identificação, revisão e tarjamento de dados pessoais e dados pessoais sensíveis em documentos e processos administrativos ou judiciais, em conformidade com a **LGPD (Lei nº 13.709/2018)**, a **LAI (Lei nº 12.527/2011)** e os **Enunciados CGU nº 1/2024 e nº 2/2024**.

## Principais Funcionalidades

* **Processamento 100% Local:** Toda a leitura, detecção e geração de arquivos ocorre exclusivamente na memória do navegador do usuário. Nenhum documento ou texto trafega pela rede.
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
* **Relatório de Auditoria LGPD / CGU:** Gera arquivo `.json` com a classificação de acesso (Público ou Restrito), contagem por categoria e fundamentação nos Enunciados CGU nº 1/2024 e nº 2/2024, sem armazenar os dados originais.
* **Perfil Institucional Opcional (UFOP):** Permite ativar sob demanda regras específicas de matrícula discente (`AA.S.NNNN`), exemplos e identidade visual institucional, mantendo o modo neutro ativado por padrão.
* **Acessibilidade:** Navegação por teclado (eMAG) e integração com **VLibras**.

## Como Usar

1. **Acesso Online:** Abra a aplicação publicada via navegador moderno (Chrome, Edge, Firefox ou Safari).
2. **Uso Offline:** Baixe o arquivo `index.html` e abra-o diretamente em qualquer computador (as bibliotecas auxiliares de PDF e ícones requerem conexão apenas na primeira carga se não estiverem em cache).
3. **Fluxo de Trabalho:**
   * Cole o texto do documento ou clique em **Abrir Arquivo (`.pdf`, `.txt`, `.md`, `.csv`)**.
   * Revise os itens destacados na aba **Revisão (Destaques)** — clique em qualquer termo para ignorar/reativar ou selecione trechos manuais com o mouse para tarjar.
   * Se abriu um PDF, utilize **Tarjar PDF Visualmente** para desenhar tarjas extras sobre imagens ou assinaturas.
   * Exporte o resultado via **Copiar Resultado**, **Baixar .TXT**, **Baixar .PDF** ou **Relatório LGPD**.

## Arquitetura e Segurança

* **Zero Backend:** Aplicação estática composta por um único arquivo `index.html`.
* **Criptografia Nativa:** Utiliza a `Web Crypto API` do navegador (`PBKDF2` com 100.000 iterações + `AES-GCM` 256 bits) para proteger chaves de pseudonimização.
* **Limitação Técnica:** Esta é uma ferramenta de apoio técnico à revisão humana. Recomenda-se sempre a conferência final do documento antes de sua publicação ou concessão de acesso externo.

## Licença e Propriedade Intelectual

O código-fonte deste software está licenciado sob a **Licença MIT** — consulte o arquivo `LICENSE` para mais detalhes.

> **Aviso sobre Marcas e Símbolos Institucionais:** A Licença MIT aplica-se exclusivamente ao código-fonte original deste repositório. Brasões, nomes oficiais e identidades visuais de instituições públicas eventualmente referenciados no modo opcional pertencem aos respectivos órgãos e não são abrangidos pela licença de software livre.
