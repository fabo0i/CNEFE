Algoritmo de Processamento para QGIS 3.44+

Gera pontos de uma planilha do Google Sheets usando o Cadastro Nacional de
Endereços para Fins Estatísticos (CNEFE 2022) do IBGE para Duque de Caxias/RJ.

Saída: um GeoPackage com quatro camadas operacionais de pontos:
  - perola_remocao
  - perola_capina_rocada_limpeza_geral
  - estevao_remocao
  - estevao_capina_rocada_limpeza_geral

E uma tabela para conferência:
  - enderecos_nao_encontrados

O arquivo CNEFE é baixado apenas na primeira execução e fica armazenado no
perfil do QGIS. Quando necessário, o algoritmo utiliza coordenadas existentes
na planilha, uma consulta online com cache e uma correspondência final com
similaridade reduzida. Não é necessária chave de API.

