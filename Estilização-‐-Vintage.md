# 🎨 Guia de Arquitetura Visual Vintage e Ícones SVG

A interface gráfica do **cloud-so-app** foi inspirada nos monitores CRT (*Cathode Ray Tube*) e teletipos dos anos 70 e 80.

### 1. Paleta de Cores e Temas CRT

O sistema CSS utiliza variáveis customizadas para alternar a renderização em tempo real:

* **CRT Âmbar (Fósforo 1978):**
  * Fundo: `#120a00` | Texto: `#ffb000` | Borda: `#805800`
* **CRT Verde Fósforo (1982):**
  * Fundo: `#001100` | Texto: `#33ff33` | Borda: `#007700`
* **Papel Teleimpressor (1965):**
  * Fundo: `#f4ecd8` | Texto: `#2b261f` | Borda: `#8c7b64`

### 2. Efeito de Linhas de Rastreio (CRT Scanlines)

O efeito visual CRT é produzido através de uma camada fixa (`.crt-overlay`) com degradê linear repetições de linhas de $4px$:

```css
.crt-overlay {
  position: fixed;
  top: 0; left: 0; width: 100vw; height: 100vh;
  background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%);
  background-size: 100% 4px;
  z-index: 999;
  pointer-events: none;
  opacity: 0.6;
}
```

### 3. Biblioteca de Ícones SVG Embutidos

Todos os ícones são vetoriais e nativos (SVG inline), garantindo tempo de carregamento zero e independência de bibliotecas externas:

* 🖥️ **Sistema Operacional:** Icone Monitor/CRT (`<rect x="2" y="3" ...>`)
* ⚡ **Processador / CPU:** Icone Chip/Microprocessador (`<rect x="4" y="4" ...>`)
* 💾 **Memória RAM / Disco:** Icone Disco/Mídia (`<ellipse cx="12" ...>`)
* 📡 **Interface de Rede:** Icone Sinal de Rede (`<path d="M5 12.55 ...">`)

---
