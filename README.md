[readme.md](https://github.com/user-attachments/files/36129031/readme.md)
# Calculadora Demonstrativa de Banda de Guarda e Regra de Decisão

Ferramenta web estática e gratuita desenvolvida como complemento prático da **Edição 02** da newsletter **Qualidade que se Aplica**, por **Wanderley Uchôa**.

🔗 **Acessar online:** [https://dekomao.github.io/calculadora-banda-guarda/](https://www.google.com/search?q=https://dekomao.github.io/calculadora-banda-guarda/)

---

## O que a ferramenta faz

Permite avaliar, de forma visual e imediata, se uma medição próxima aos limites de especificação garante conformidade quando se considera a **incerteza expandida $U$ ($k = 2$)**.

- **Entradas:** nome da característica, Limite Inferior (`LIE`), Limite Superior (`LSE`), Valor Medido, Incerteza Expandida `U (±)` e unidade.
- **Classificação automática (Banda de Guarda simétrica $w = U$):**
  - **Aceitação Garantida:** medição dentro de `[LIE + U, LSE - U]`.
  - **Zona de Incerteza:** intervalo `[medido - U, medido + U]` cruza o `LIE` ou o `LSE`.
  - **Rejeição Garantida:** intervalo inteiro fora dos limites de especificação.
- **Visualização gráfica:** barra horizontal com zonas verde (aceitação garantida), âmbar (banda de guarda) e marcador do intervalo de medição.
- **Exemplos simulados pré-carregados:** três leituras ilustrativas para a cota `24,00 ± 0,20 mm` com `U = ± 0,04 mm` (`24,18 mm` na zona de incerteza, `24,12 mm` aprovada e `24,25 mm` rejeitada).
- **Exportação:** gera arquivo `.csv` com o histórico das avaliações da sessão.

---

## Como usar

1. Acesse diretamente pelo [GitHub Pages](https://www.google.com/search?q=https://dekomao.github.io/calculadora-banda-guarda/) ou baixe o arquivo `index.html` para abrir localmente no navegador (funciona offline, sem cadastro e sem envio de dados).
2. Clique em **Carregar 3 Exemplos** para explorar o cenário demonstrativo.
3. Preencha os valores reais da sua cota e clique em **Avaliar e Adicionar**.
4. Clique em **Exportar CSV** para registrar a simulação.

---

## Limites de uso

Este é um **modelo educacional demonstrativo** baseado em banda de guarda simétrica ($w = U$, critério conservador). Ele não substitui certificados de calibração, estudos de MSA (Gage R&R), procedimentos internos, regras contratuais de decisão (como ILAC-G8 ou ISO 14253-1) nem a aprovação formal de uma pessoa autorizada.

---

## Autor

**Wanderley Uchôa** — Qualidade, NPI e Dados Industriais  
Newsletter **Qualidade que se Aplica** (LinkedIn)
