# Aula Técnica Interativa — Protocolo SPI (Serial Peripheral Interface)

**Autor:** Prof. Epaminondas Aparecido da Silva  
**Instituição / Padrão Visual:** SENAI — Eletrônica Digital / Automação Industrial / Sistemas Embarcados  
**Formato:** 100% Offline (HTML único autossuficiente + `index.html` pronto para GitHub Pages)

---

## 🎯 Sobre a Aula

Material didático interativo completo sobre o **Protocolo SPI (Serial Peripheral Interface)**, projetado para uso em sala de aula (projetor 16:9), estudo em smartphone, laboratório de eletrônica/automação e impressão em apostila PDF A4.

### Conteúdo Programático (20 Slides Interativos)
1. **Capa Cinematográfica** + **Vídeo de Apresentação Embutido (Modal 16:9, ~1 min, 60 FPS, offline, com narração PT-BR e 5 capítulos clicáveis)**
2. **Por que dominar o Protocolo SPI?** (4 pilares industriais)
3. **História e Evolução** (Motorola 68HC11 → Memórias Flash & SD Card → Quad-SPI / Indústria 4.0)
4. **Fundamentos Teóricos e Construção** (SCLK, MOSI/COPI, MISO/CIPO, SS/CS + Shift Registers circulares em SVG)
5. **Modos de Operação SPI (CPOL e CPHA)** (Modos 0, 1, 2 e 3 com diagrama de temporização SVG)
6. **Topologia / Arquitetura + Analogia Prática** (Independente com múltiplos CS vs. Daisy-Chain)
7. **Comparação com Tecnologias Relacionadas & Sucessoras + 6 Livros e Normas de Referência** (SPI vs. I²C vs. UART vs. QSPI/MIPI I3C)
8. **Montagem Real na Bancada** (foto realista fiel à topologia)
9. **Apresentação Interativa dos Componentes** (Foto Grande → clique reduz suavemente para ícone no canto + marca d'água no fundo com detalhes técnicos e fala sugerida do professor)
10. **Bancada — Slide A:** Tabela completa de ligações, cores de jumpers, níveis 3,3 V / 5 V e cuidados de segurança
11. **Bancada — Slide B:** Diagrama SVG grande de conexão + painel do **Tektronix DPO1052 (2 canais, 50 MHz, 12-bit, SPI Decode via Timeout)**
12. **Passo a Passo Prático (6 slides — Passos 1 a 6):** Inspeção de alimentação, cabeamento do barramento, endereçamento CS1/CS2, pontas de prova e Decode SPI no DPO1052 (em 3 etapas), captura e leitura bit a bit, validação de clock e integridade de sinal
13. **Simulador Interativo SPI ao Vivo (SVG/JS):** Envio Full-Duplex byte a byte, seleção de Modo SPI (0–3), cenários normais e de falha (MOSI/MISO invertidos, CPOL/CPHA incompatível, CS flutuante, colisão de barramento)
14. **Diagnóstico Rápido de Falhas + Código de Teste (C/Arduino) + Checklist Interativo de Bancada**
15. **Quiz Interativo (8 questões)** com feedback imediato e impressão limpa em PDF (sem gabarito)

---

## 🛠️ Recursos Didáticos e Controles

| Recurso | Como usar |
| :--- | :--- |
| **4 Modos de Exibição** | `Auto`, `Projetor 16:9` (1280×720 sem barra de rolagem), `Smartphone` (swipe + `⛶ Tela Cheia` + rotação horizontal automática para 16:9) e `Doc A4 / PDF` |
| **Redimensionamento ao Vivo** | `A− / A+` (expande texto lateralmente no 16:9 sem rolagem), `🖼− / 🖼+` (redimensiona imagens/SVGs), `↺` (restaura padrão) |
| **Modo Foco Prezi** | Clique em qualquer imagem/SVG ou pressione `Z` (Zoom 60%–400%, arrastar Pan, duplo clique 220%) |
| **Holofote Global** | Botão `🔦 Holofote` ou tecla `L` (funciona em imagens, SVGs e textos com destaque amarelo ao passar o mouse; raio ajustável com `Shift + Scroll` ou `+`/`-`) |
| **Navegação por Teclado** | `←` / `→` ou `Espaço` (trocar slide), `F` (tela cheia), `Z` (zoom Prezi), `L` (holofote), `Esc` (fechar modais) |

---

## 🚀 Como Usar Offline

Basta abrir `index.html` (ou `aula-protocolo-spi-senai.html`) em qualquer navegador moderno (Chrome, Edge, Firefox, Safari) — **não requer internet, servidor ou instalação**.

---

*Material desenvolvido sob autoria do **Prof. Epaminondas Aparecido da Silva** — Padrão Visual SENAI.*
