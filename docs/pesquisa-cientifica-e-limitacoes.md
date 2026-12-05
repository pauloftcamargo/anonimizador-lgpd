# Pesquisa Científica e Limitações Técnicas — Módulo 3

## 1. Anonimização vs. pseudonimização na pesquisa
- **Anonimização:** quando o processo é irreversível por meios técnicos razoáveis e disponíveis, o dado deixa de ser dado pessoal nos termos da LGPD (art. 5º, III, e art. 12). No Módulo 3, o modo de anonimização não gera chave de restauração.
- **Pseudonimização:** quando o identificador é substituído por código com possibilidade de vinculação ou reversão, o dado continua sujeito à LGPD e exige controle de acesso adequado ao protocolo do estudo.

## 2. O que não é incorporado diretamente no app web
- **Cálculo estatístico formal de risco:** indicadores como *k*-anonimato, *l*-diversidade e *t*-closeness exigem análise multivariada de toda a base simultaneamente e ferramentas estatísticas especializadas quando houver exigência formal do estudo ou repositório.
- **Detecção automática de contexto em textos longos:** entrevistas, relatos abertos ou descrições de casos específicos podem identificar pessoas por meio de combinações de cargo, unidade, período ou fato singular mesmo sem dados diretos; nesses casos, a leitura e revisão humana continuam indispensáveis.

## 3. Boas práticas para o módulo CSV simples
- Utilize arquivos `.csv` em UTF-8 separados por vírgula (`,`) ou ponto e vírgula (`;`).
- Confira a pré-visualização das primeiras linhas antes de baixar o arquivo tratado.
- Para bases extensas com dezenas de milhares de linhas, prefira dividir a base, usar planilha própria ou recorrer a ferramenta dedicada.
