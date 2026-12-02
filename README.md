# Precificador Universal

Aplicativo web para calcular o preço de venda de qualquer produto ou serviço, com custos detalhados de materiais e mão de obra.

## Como usar

1. Em **Dados do produto**, informe o nome e o rendimento (quantas unidades o lote produz).
2. Em **Materiais**, informe: quantidade usada, unidade de uso, preço da embalagem, conteúdo da embalagem e sua unidade.
3. Em **Mão de obra**, informe função, quantidade e valor por unidade.
4. Em **Custos adicionais**, inclua embalagem, frete, taxas etc.
5. Ajuste os **Parâmetros** (encargos, overhead, impostos, margem, comissão, financeiro). Os impostos podem ser informados manualmente ou calculados pela alíquota efetiva do **Simples Nacional** (Anexos I a V e Fator R).
6. O **preço de venda** é recalculado na hora e o resumo mostra para onde vai cada real do preço (custo, impostos, comissão, financeiro e lucro).

## Funcionalidades

- Conversão automática de unidades (mg/g/kg/t, mL/L/m³, mm/cm/m, cm²/m²) com aviso de unidades incompatíveis
- Custo real por unidade e perda/desperdício por material
- Encargos, overhead, impostos, margem, comissão e financeiro configuráveis (percentuais sobre o preço de venda)
- Alíquota efetiva do Simples Nacional (LC 123/2006, tabelas vigentes em 2026)
- Lucro em R$, markup e composição do preço
- Biblioteca de produtos salvos no navegador, com backup e restauração em arquivo
- Exportação em CSV compatível com o Excel em português
- Impressão / PDF em layout claro
- Layout responsivo para celular
- 4 exemplos prontos

## Publicação

Publicado via GitHub Pages a partir da branch `main`.
