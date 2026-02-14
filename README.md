# Red Dead Revolver Loader

Um componente de carregamento (loader) altamente estilizado e animado, inspirado na interface e estética de jogos de faroeste (Red Dead Redemption). O projeto utiliza **HTML5**, **CSS3** e **SVG** para criar uma animação complexa de um tambor de revólver.

## 🤠 Funcionalidades

Este loader simula a mecânica de um revólver durante o carregamento:
* **Cilindro Animado:** O tambor (`rdr-cylinder`) rotaciona apresentando as câmaras.
* **Sistema de Câmaras:** Cada câmara contém uma bala (`rdr-bullet`) e o ícone clássico de "Dead Eye" (`rdr-dead-eye-x`).
* **Efeitos Visuais:** Inclui contêineres para fumaça (`rdr-smoke`) e faíscas (`rdr-spark`) que são disparados via animação CSS.
* **Animação do Cão:** O martelo do revólver (`rdr-hammer`) interage com o movimento.
* **Progresso Circular:** Um anel SVG (`rdr-ring-svg`) que pode ser sincronizado com o tempo de carregamento.

## 🏗 Estrutura do Projeto

A hierarquia de classes segue o prefixo `rdr-` para evitar conflitos de estilo:

* **`.rdr-revolver-loader`**: O container principal que centraliza todos os elementos.
* **`.rdr-cylinder`**: O tambor rotativo que abriga as 6 câmaras.
* **`.rdr-text-wrapper`**: Área de texto estilizada para mensagens de "Loading" e "Story Mode".
* **SVG Circles**: Utilizados para criar o contorno de progresso circular com precisão matemática.

## 🛠 Tecnologias

* **HTML5 Semântico**
* **CSS3 Avançado**: Keyframes, transformações 2D/3D e posicionamento absoluto.
* **SVG**: Para renderização nítida do anel de progresso.

## 🚀 Como Utilizar

1.  Mantenha o arquivo `style.css` (contendo as animações de rotação e efeitos) no mesmo diretório do seu HTML.
2.  Importe o arquivo no `<head>` conforme o código fornecido.
3.  O loader é responsivo e pode ser ajustado alterando as variáveis de tamanho no CSS.

---
**Nota:** Este projeto é focado em UI/UX Design e animações puras de CSS.

<img width="163" height="197" alt="image" src="https://github.com/user-attachments/assets/9d8336fb-ce5f-4f02-acec-9def1b9c5edb" />
