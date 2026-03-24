# 💇‍♀️ Studio Bella Arte — Landing Page

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-✅%20Mobile--First-green?style=for-the-badge)

> Landing page institucional para um salão de beleza fictício, desenvolvida como projeto de portfólio.

---

## 📖 Sobre o Projeto

O **Studio Bella Arte** é uma landing page moderna e responsiva criada para um salão de beleza localizado em Macaé, Rio de Janeiro. O projeto foi desenvolvido com foco em **conversão de clientes**, utilizando boas práticas de design, UX e SEO on-page.

Este é um projeto de **portfólio pessoal**, desenvolvido por **Guilherme Braga**, demonstrando habilidades em HTML5, CSS3 e design responsivo.

---

## ✨ Funcionalidades

- ✅ **Design Mobile-First** — Layout adaptativo para mobile, tablet e desktop
- ✅ **Header Sticky** — Navegação fixa com efeito glassmorphism (blur)
- ✅ **Hero Section** — Banner fullscreen com chamada para ação
- ✅ **Seção de Estatísticas** — Números de credibilidade (clientes, avaliações, etc.)
- ✅ **Cards de Serviços** — 6 serviços com imagens, descrições e preços
- ✅ **Galeria de Portfólio** — Grid de 9 imagens com overlay interativo
- ✅ **Seção Sobre Nós** — História, diferenciais e "Como Funciona"
- ✅ **Depoimentos** — Cards de clientes com fotos e avaliações
- ✅ **Localização** — Endereço, horários e mapa do Google Maps
- ✅ **CTA WhatsApp** — Botão flutuante com animação de pulse
- ✅ **SEO Otimizado** — Meta tags e Open Graph para redes sociais

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|------------|-----|
| **HTML5** | Estrutura semântica da página |
| **CSS3** | Estilização com variáveis customizadas, Grid e Flexbox |
| **Google Fonts** | Tipografia (Poppins + Inter) |
| **Google Maps Embed** | Mapa de localização interativo |

---

## 📁 Estrutura de Pastas

```
salao-beleza-dois/
│
├── index.html              # Página principal
├── style.css               # Todos os estilos
├── README.md               # Documentação do projeto
│
└── img/                    # Assets de imagem
    ├── salao-banner.jpg    # Banner principal (Hero)
    ├── nosso-salao.jpg     # Foto do salão (seção Sobre)
    ├── corte-feminino.jpg  # Imagens dos serviços
    ├── coloracao.jpg
    ├── escova.jpg
    ├── corte-masculino.jpg
    ├── tratamento-capilar.jpg
    ├── manicure.jpg
    ├── portifolio-1.jpg    # Fotos do portfólio (1-9)
    ├── portifolio-2.jpg
    ├── ...
    ├── portifolio-9.jpg
    ├── cliente-1.jpg       # Fotos dos clientes (depoimentos)
    ├── cliente-2.jpg
    └── cliente-3.jpg
```

---

## 🎨 Design System

### Paleta de Cores

| Cor | Hex | Uso |
|-----|-----|-----|
| Primária | `#1A1A2E` | Header, títulos, rodapé |
| Acento | `#C9A96E` | Botões, destaques, preços |
| Fundo | `#FDFBF8` | Background principal |
| Fundo Alt | `#F4EFE8` | Background alternativo |
| WhatsApp | `#25D366` | Botão flutuante |

### Tipografia

- **Títulos:** Poppins (700, 800)
- **Corpo:** Inter (400, 500)

### Breakpoints Responsivos

| Dispositivo | Largura | Layout |
|-------------|---------|--------|
| Mobile | < 768px | 1 coluna |
| Tablet | ≥ 768px | 2 colunas |
| Desktop | ≥ 1024px | 3-4 colunas + navegação visível |

---

## 🚀 Como Usar

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/salao-beleza-dois.git
   ```

2. **Navegue até a pasta:**
   ```bash
   cd salao-beleza-dois
   ```

3. **Abra o arquivo `index.html` no navegador:**
   - Duplo clique no arquivo, ou
   - Use o Live Server do VS Code, ou
   - Pelo terminal:
     ```bash
     start index.html        # Windows
     open index.html         # macOS
     xdg-open index.html     # Linux
     ```

> ℹ️ **Nota:** Não é necessário instalar dependências ou configurar um servidor. O projeto é 100% estático.

---

## 📱 Responsividade

O site utiliza uma abordagem **Mobile-First** com media queries progressivas:

```css
/* Tablet */
@media (min-width: 768px) { ... }

/* Desktop */
@media (min-width: 1024px) { ... }
```

**Recursos responsivos incluem:**
- Grids adaptativos (1 → 2 → 3/4 colunas)
- Navegação que se adapta ao tamanho da tela
- Imagens com `object-fit` para cobertura adequada
- Tipografia com tamanhos relativos (`rem`)

---

## 👨‍💻 Autor

**Guilherme Braga**

Desenvolvedor Front-End apaixonado por criar experiências web modernas e responsivas.

---

## 📄 Licença

Este projeto é de uso livre para fins de **portfólio e estudo**.

---

<p align="center">
  <sub>Desenvolvido com 💛 por Guilherme Braga</sub>
</p>