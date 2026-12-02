# Precificador Universal

Aplicativo web para calcular o preço de venda de qualquer produto ou serviço, com custos detalhados de materiais e mão de obra.

## Como usar

1. Em **Materiais**, informe: quantidade usada, unidade de uso, preço da embalagem, quantidade na embalagem e unidade da embalagem.
2. Em **Mão de obra**, informe função, quantidade e valor por unidade (use a **Calculadora de valor-hora** se não souber quanto vale sua hora).
3. Em **Custos adicionais**, inclua embalagem, frete, taxas, etc.
4. Ajuste os **Parâmetros**: regime tributário, encargos, custos indiretos, impostos, margem, comissão, financeiro e arredondamento.
5. O **preço de venda** e sua composição aparecem no resumo, atualizados enquanto você digita.

## Funcionalidades

- Conversão automática de unidades: massa (mg/g/kg/t), volume (mL/L/m³), comprimento (mm/cm/m), área (cm²/m²) e contagem (un/dúzia/cento)
- Aviso de unidades incompatíveis, valores negativos e quantidade zero
- Perda/desperdício por material
- Composição do preço: custo, impostos, financeiro, comissão e lucro em R$ e %
- Preço mínimo (lucro zero) e simulador de preço de mercado
- Calculadora de valor-hora
- Presets de regime tributário (MEI, Simples Nacional, Lucro Presumido)
- Arredondamento comercial (R$ 0,10, R$ 0,50, real inteiro, ,90, ,99)
- Vários produtos salvos (abrir, duplicar, excluir) e rascunho salvo automaticamente
- Backup e importação em JSON; exportação em CSV compatível com Excel
- Impressão / PDF com layout claro
- Instalável no celular e funciona offline (PWA)
- 4 exemplos prontos

Os dados ficam apenas no navegador (localStorage).

## Publicação

Publicado via GitHub Pages a partir da branch `main`.
