# 🐍 Jogo da Naja — Snake em Python

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Pygame](https://img.shields.io/badge/Pygame-FF0000?style=flat-square&logo=pygame&logoColor=white)](https://www.pygame.org/)

O clássico **jogo da cobrinha** (Snake) em Python com Pygame — com **10 tipos de comida**, cada um com sprite, cor e **efeito sonoro próprios**.

## ✨ Funcionalidades

- 🍎 **10 comidas diferentes** — cada fruta tem imagem (`0.png`–`9.png`), som (`0.wav`–`9.wav`) e cor de fallback próprios
- 📈 **Crescimento** — a cobra cresce a cada comida e ganha 1 ponto
- 💥 **Colisão** — fim de jogo ao bater na parede ou no próprio corpo
- 🔁 **Reinício rápido** — `Espaço` recomeça na hora, sem voltar ao menu
- 🎨 **Fallbacks gráficos** — se faltar a imagem, a comida aparece como círculo colorido (o jogo nunca quebra)

## 🎮 Controles

| Tecla | Ação |
|---|---|
| ⬆️ ⬇️ ⬅️ ➡️ Setas | Mover a cobra |
| `Espaço` | Reiniciar após o *Game Over* |
| Fechar a janela | Sair do jogo |

> A cobra não pode voltar direto para trás (ex.: ao ir para a direita, não é possível ir para a esquerda no mesmo passo).

## 🚀 Requisitos e execução

- **Python 3.7+**
- **Pygame** (`pip install pygame`)

```bash
git clone https://github.com/DevMarinhou/Snake-game-in-Python-using-pygame.git
cd Snake-game-in-Python-using-pygame
pip install pygame
python "Jogo da naja.py"
```

## 📁 Estrutura

```
├── Jogo da naja.py   # código completo (classe Cobra, loop principal, colisão)
├── 0.png … 9.png     # sprites das 10 comidas
├── 0.wav … 9.wav     # sons de cada comida
└── README.md
```

**Arquitetura do código:** classe `Cobra` (movimento, crescimento, desenho), função `nova_fruta()` (posição e tipo aleatórios), laço principal com estados de jogo e placar — tudo em um único arquivo, ideal para quem está começando com Pygame.

## 💡 Ideias para evoluir

- Velocidade progressiva a cada ponto
- Placar recorde salvo em arquivo
- Modo multiplayer no mesmo teclado

## 📄 Licença

Projeto acadêmico sem licença formal — sinta-se à vontade para usá-lo como referência de estudo.
