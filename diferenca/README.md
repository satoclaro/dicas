# Guia Didático: Internet Coaxial (HFC) vs. Fibra Óptica (GPON)

Este pacote contém uma página web interativa e didática (`index.html`) desenvolvida para explicar as diferenças técnicas, arquiteturais e práticas entre conexões de banda larga **HFC (Hybrid Fiber-Coaxial)** e **GPON (Gigabit Passive Optical Network)**.

---

## 📁 Estrutura do Pacote

- `index.html`: Documento HTML5 autônomo (com CSS e JavaScript embutidos, sem dependências externas) contendo explicações técnicas, diagrama arquitetural em SVG, tabela comparativa, simulador interativo de desempenho e perguntas frequentes.
- `README.md`: Documentação do projeto, instruções de uso e histórico de versões.

---

## 🚀 Como Visualizar

1. Extraia o conteúdo deste arquivo `.zip` em qualquer pasta do seu computador.
2. Dê um duplo clique no arquivo `index.html` para abri-lo diretamente no seu navegador padrão (Chrome, Edge, Firefox, Safari).
3. Não é necessário servidor web ou conexão com a internet para visualizar o conteúdo.

---

## 🧠 Conteúdo Abordado no HTML

1. **Fundamentos das Tecnologias:** Definição de HFC (DOCSIS, sinal elétrico/RF, nó óptico) e GPON/FTTH (fibra ponta a ponta, pulsos de luz, rede passiva).
2. **Arquitetura Visual (SVG):** Diagrama comparando o trajeto do sinal desde a central da operadora (CMTS vs. OLT), passando pelos equipamentos de rua (Nó Óptico/Amplificador vs. Splitter Passivo) até o modem residencial (Cable Modem vs. ONT).
3. **Comparativo Técnico:** Tabela detalhando meio físico, simetria de download/upload, latência/jitter, imunidade eletromagnética e comportamento em quedas de energia.
4. **Simulador Interativo:** Ferramenta em JavaScript para testar cenários reais (Streaming 4K, Jogos Online, Home Office e Criação de Conteúdo) sob diferentes níveis de congestionamento da rede.
5. **Mitos e Verdades (FAQ):** Respostas diretas às dúvidas mais comuns na contratação de planos de internet.

---

## 📋 Histórico de Atualizações (Changelog)

### [v1.0.0] - 2026-12-03
- **Criação inicial:** Estrutura completa do guia didático em `index.html` com design responsivo.
- **Diagrama Arquitetural:** Adicionado diagrama vetorial (SVG) ilustrando a diferença entre rede híbrida ativa (HFC) e rede óptica passiva (GPON).
- **Simulador Interativo:** Implementado simulador dinâmico por perfil de uso e horário de pico.
- **Documentação:** Criado `README.md` com guia de uso e controle de versões.
