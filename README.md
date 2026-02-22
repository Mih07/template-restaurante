# 🍱 Restaurante - Cardápio Semanal Dinâmico

Este é um sistema de cardápio digital especializado para negócios de refeições diárias (marmitarias). O grande diferencial deste projeto é a **lógica de exibição por data**, que altera automaticamente os pratos visíveis de acordo com o dia da semana.

## 🌟 O Diferencial Técnico
Diferente de um cardápio estático, este projeto utiliza o objeto `Date()` do JavaScript para identificar o dia atual e filtrar o array de produtos em tempo real. Isso evita que o cliente peça um prato que só está disponível em outros dias, reduzindo erros e cancelamentos.

## ✨ Funcionalidades
- **Filtro Automático por Dia:** Exibe apenas as opções disponíveis para o dia corrente (Segunda a Sexta).
- **Seção de Destaques:** Carrossel horizontal para promover os pratos principais do dia.
- **Tamanhos P, M e G:** Sistema de seleção de tamanho com atualização dinâmica de preço no carrinho.
- **Integração com WhatsApp:** Envio da lista de itens escolhidos diretamente para o atendente.

## 🛠️ Tecnologias
- **React.js**: Gerenciamento de estado (useState) para o carrinho e filtros.
- **Vite**: Performance otimizada para carregamento mobile.
- **JavaScript (ES6+)**: Lógica de filtros e manipulação de arrays (`filter`, `map`, `reduce`).
- **CSS Flexbox**: Layout adaptável para qualquer tamanho de tela.

## Acesse
https://template-restaurante-three.vercel.app/

