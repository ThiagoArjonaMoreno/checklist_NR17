Checklist Dinâmico de Conformidade NR17 -- Ergonomia

Ação educacional gratuita e de código livre do Prof. Thiago Moreno

Ferramenta web em arquivo único (HTML/CSS/JS) para apoio a estudos, simulações e verificações preliminares de conformidade com a Norma Regulamentadora nº 17 (NR17 -- Ergonomia).

[]  O QUE É ESTA FERRAMENTA?

O Checklist Dinâmico de Conformidade NR17 é uma aplicação leve que roda direto no navegador, sem necessidade de instalação, servidor ou banco de dados externo.

Ela foi elaborada para estudos, simulações e prática acadêmica, e disponibilizada gratuitamente pelo Prof. Thiago Moreno para colegas e estudantes que precisam desenvolver análises de conformidade com os itens da NR17 (atualizada pela Portaria MTP nº 423/2021 e alterações correlatas), além de servir de inspiração para que profissionais e alunos construam suas próprias ferramentas digitais em Segurança e Saúde no Trabalho (SST).

Acesse a ferramenta pelo link: https://thiagoarjonamoreno.github.io/checklist_NR17/

[] AVISO LEGAL E TÉCNICO -- IMPORTANTE!

Não é uma AEP e muito menos uma AET completa: esta ferramenta funciona exclusivamente como um roteiro de verificação de conformidade normativa e apoio didático. Ela não substitui a Avaliação Ergonômica Preliminar (AEP) formal nem a Análise Ergonômica do Trabalho (AET), que exigem observação da atividade real, escuta dos trabalhadores, métodos específicos e responsabilidade técnica legalmente habilitada.

Validação da Severidade: conforme destacado dentro da própria aplicação, um médico do trabalho sempre deverá ser consultado para auxiliar na indicação e validação da severidade dos riscos ergonômicos à saúde dos trabalhadores.

[] RECURSOS E FUNCIONALIDADES

Base Normativa Completa (9 Categorias e 90 Itens):

Gestão Ergonômica, AEP, AET e PGR (NR17.3 / NR01)

Organização do Trabalho, Ritmo e Pausas (NR17.4)

Levantamento, Manuseio e Transporte de Cargas (NR17.5)

Mobiliário e Concepção Postural (NR17.6)

Máquinas, Equipamentos e Ferramentas (NR17.7 / NR12)

Condições Ambientais de Conforto (NR17.8)

Operadores de Checkout (NR17 Anexo I)

Teleatendimento e Telemarketing (NR17 Anexo II)

Requisitos Ergonômicos Integrados de Outras NRs (NR06 a NR38)

Triagem Dinâmica de Módulos (Generalista → Focado): ative apenas as categorias aplicáveis ao cenário analisado para manter o preenchimento limpo e objetivo.

Guias Visuais em SVG Integrados: diagramas vetoriais expansíveis sobre postura sentada, zonas de alcance / antropometria, limite horizontal de 60 cm para cargas e alternância postural.

5 Status de Avaliação:

C -- Conforme

PC -- Parcialmente Conforme

NC -- Não Conforme

PER -- Pericialmente (abre seletor obrigatório indicando se requer AET, ferramenta ergonômica específica, medição quantitativa ou avaliação médica/PCMSO)

N/A -- Não Aplicável

Fonte / Circunstância da Exposição e Duplicação de Itens: cada requisito possui um campo próprio para descrever onde e como a exposição ocorre, além do botão + Duplicar item para registrar múltiplas circunstâncias independentes (3.5-b, 3.5-c, etc.) com remoção individual.

Cálculo de Aderência em Tempo Real: barra fixa no topo exibindo o percentual de conformidade dos itens aplicáveis e os contadores por status, mudando de cor conforme o nível de atenção.

Matriz de Risco (P × S) e Matriz GUT Condicionais: exibidas automaticamente apenas nos itens PC ou NC, mantendo a tela limpa nos demais.

Persistência Local e Backup JSON: salvamento automático no localStorage do navegador, com botões para Exportar JSON, Importar JSON e Limpar Dados.

Relatório Final / Exportação em PDF: painel visual pronto para impressão (window.print()) com:

Filtros rápidos para escolher quais status (NC, PC, PER, C, N/A) aparecerão no relatório;

Gráfico circular (gauge) de aderência à NR17 e barras por categoria;

Matriz de calor 5×5 (Probabilidade × Severidade) com os códigos dos itens em cada quadrante;

Plano de ação automático organizado em 3 níveis de urgência (Alta, Média e Baixa).

[] COMO USAR ESSA FERRAMENTA, PARA ESTUDOS PRÁTICOS

Baixe ou abra o arquivo checklist-nr17.html diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).

Preencha os dados de Identificação da Auditoria / Inspeção.

Na Triagem Dinâmica, marque apenas os módulos que se aplicam à sua análise.

Avalie cada item, descreva a Fonte / Circunstância da Exposição e, se necessário, clique em + Duplicar item.

Ao finalizar, clique em Gerar Relatório Final / PDF, ajuste os filtros desejados e use Imprimir / Salvar PDF.

[] ESTRUTURA DO PROJETO

/ ├── checklist-nr17.html # Aplicação completa (HTML + CSS + JS + SVGs inline) └── README.md # Documentação do projeto

[] LICENÇA E TERMOS DE USO

Este projeto é 100% gratuito e de código livre para fins educacionais, acadêmicos, simulações, estudos e uso não comercial, sendo disponibilizado pelo Prof. Thiago Moreno.

Uso Não Comercial / Educacional: você pode usar, estudar, modificar e compartilhar livremente esta ferramenta, mantendo os devidos créditos ao criador (Prof. Thiago Moreno).

Uso Comercial: caso uma pessoa ou organização opte por utilizar esta ferramenta (ou derivados substanciais dela) de forma comercial sem autorização prévia do elaborador, compromete-se a direcionar 15% (quinze por cento) dos lucros obtidos com esse uso aos criadores do projeto.

Desenvolvido para inspirar estudantes e profissionais de SST e Ergonomia a criarem suas próprias soluções.
