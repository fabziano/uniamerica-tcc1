# Template do Projeto de Pesquisa - TCC I (Engenharia de Software)

Este repositório contém o template em LaTeX configurado para o desenvolvimento do Projeto de Pesquisa da disciplina de Trabalho de Conclusão de Curso I (TCC I) do curso de Engenharia de Software do Centro Universitário União das Américas.

O modelo está estruturado de forma modular para facilitar o preenchimento de cada etapa do projeto.

## Estrutura do Modelo

* `main.tex`: Arquivo principal. É ele quem junta todas as partes e deve ser compilado para gerar o PDF.
* `config.sty`: Arquivo de configuração (contém as margens, fontes e pacotes utilizados).
* `referencias.bib`: Arquivo para inserção das fontes bibliográficas em formato BibTeX.
* `secoes/`: Pasta que contém os arquivos `.tex` de cada parte do projeto (Introdução, Tema, Problema, Metodologia, etc.).

## Como Utilizar

### No Overleaf (Recomendado)
1. Faça o download deste repositório no formato `.zip`.
2. No Overleaf, crie um novo projeto clicando em "Novo Projeto" > "Carregar Projeto" (Upload Project) e envie o arquivo `.zip`.
3. Certifique-se de que o arquivo `main.tex` está definido como o arquivo principal para a compilação.

### Localmente (VS Code, TeXstudio, etc.)
1. Clone o repositório: `git clone https://github.com/fabziano/uniamerica-tcc1.git`
2. Abra a pasta no seu editor LaTeX.
3. Compile a partir do `main.tex` utilizando o compilador PdfLaTeX (ou LaTeX padrão) junto com o BibTeX para as referências.

## Instruções de Preenchimento

* **Dados institucionais:** Os textos de capa e folha de rosto já estão configurados para o curso de Engenharia de Software da UniAmérica.
* **Escrita:** Não altere a estrutura do arquivo `main.tex`. Escreva o conteúdo de cada seção diretamente no seu respectivo arquivo dentro da pasta `secoes/`.