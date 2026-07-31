# 📊 BI Executivo & Faturamento — Royalties Dashboard

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

![Dashboard Preview](preview.png)

Um painel analítico de **Business Intelligence e Faturamento** desenvolvido sob medida para controle de Royalties e faturamento de franquias. O sistema consolidado e detalhado permite que os gestores monitorem a saúde financeira da rede, apliquem descontos parametrizados e acompanhem o crescimento de forma transparente.

---

## 🎨 Design System & Estética Premium

A interface utiliza uma estética moderna e profissional, focada em visualização de dados de alta sofisticação:
*   **Modos Consolidado e Detalhado:** Chaveamento ágil entre a visão de faturamento de franquias (consolidado) e a listagem unitária de clientes ativos com seus respectivos honorários.
*   **Controles de Escopo Dinâmicos:** Seletor de data e histórico de tendência mensal parametrizável (últimos 3, 6 ou 12 meses) com auto-ajuste de gráficos e valores.
*   **Micro-Animações Reativas:** Efeitos visuais polidos com transições de estados suaves para accordions de detalhes das unidades.

---

## 🔒 Regras de Negócio e Engenharia Financeira

### 1. Cálculo Híbrido de Royalties
O faturamento mensal devido por cada unidade da rede de franquias baseia-se em uma lógica comparativa de máximo ($\max$), garantindo a sustentabilidade do modelo de negócios:
1. **Royalties Fixo Contratual ($RF$):** Valor fixo mensal pré-estabelecido em contrato (ex: R$ 530,00, R$ 377,00 ou R$ 266,00).
2. **Royalties Variável ($RV$):** Soma do percentual cobrado (alíquota padrão de 12%) sobre os honorários individuais dos clientes ativos migrados:
   $$RV = \sum_{i=1}^{N} \left( \text{honorario}_i \times 0.12 \right)$$
3. **Valor Devido ($RT$):** O sistema calcula automaticamente o maior valor entre a cota fixa e a variável:
   $$RT = \max(RF, RV)$$
*   **Regra de Garantia Mínima:** Caso o faturamento variável de clientes de uma franquia fique abaixo do limite estipulado, o sistema retorna automaticamente ao valor Fixo Contratual, protegendo as margens operacionais da franqueadora.

### 2. Normalização Inteligente e Resolução de Duplicidades
Para evitar duplicidades e desalinhamento de dados devido a discrepâncias entre as chaves do banco de dados (nomes abreviados como `"ITU"`, `"LINS"`) e o retorno da API ERP (nomes completos como `"CF CONTABILIDADE ITU LTDA"`), implementou-se o algoritmo de match híbrido em duas etapas:
- **Normalização de String (`cleanFranchiseName`):** Remove acentuações, caracteres especiais, força caixa alta e filtra stopwords corporativas (`CF`, `CONTABILIDADE`, `LTDA`, etc.).
- **Match por Substring Híbrido:** Associa com precisão os clientes às respectivas bases de franquia sem gerar inconsistências ou duplicar linhas com valores nulos.

---

## 🚀 Fluxo de Dados e Integração de APIs

```mermaid
graph TD
    %% Fontes de Dados
    subgraph Fontes ["Fontes Externas"]
        Onety[API ERP - Onety]
        Configs[(Parâmetros Contratuais)]
    end

    %% Processamento
    subgraph Processamento ["Camada de Normalização (Front-end)"]
        Clean[cleanFranchiseName]
        Calc[Motor de Cálculo RT = Max RF, RV]
        Onety --> Clean
        Configs --> Calc
        Clean --> Calc
    end

    %% Apresentação
    subgraph Apresentacao ["Visualização e Relatórios"]
        Consolidado[Tabela de Franquias Consolidada]
        Detalhado[Listagem de Clientes e Honorários]
        Excel[Exportações XLSX - Resumo & Detalhes]
        Calc --> Consolidado
        Calc --> Detalhado
        Calc --> Excel
    end
```

---

## 🛡️ Segurança, Compliance e Auditoria

*   **Validação de Entradas no Front-end:** Mascaramento rigoroso de moedas e impedimento de valores negativos.
*   **Trilha de Auditoria Compulsória (`audit_log`):** Toda alteração manual em honorários de clientes ou valores contratuais de royalties fixos gera uma linha de log imutável detalhando o autor da alteração, o valor antigo e o novo valor.
*   **Segurança via API Middleware:** O dashboard comunica-se com o banco de dados por meio de rotas seguras que exigem cabeçalhos de autorização com tokens válidos (JWT), delegando o controle de acessos baseados em perfil (Manager, Collaborator e Guest) para a camada de backend da aplicação.

---

## 📜 Licença

Distribuído sob a licença MIT. Veja `LICENSE` para mais informações.

---
*Projeto desenvolvido por **Pedro Luis** durante o estágio na **CF Contabilidade**.*  
*Focado em excelência técnica, business intelligence e segurança de dados corporativos.*
