# A corrida da tensão e da corrente ⚡

**By Prof. Eng. C. Olivares**

Animação 3D interativa que mostra, de forma simples e visual, como se comportam a **resistência**, o **condensador** e a **bobine** em corrente **alternada (AC)** e **contínua (DC)**.

Foi pensada para alunos do 10.º ano (≈15 anos) dos cursos profissionais de eletricidade e eletrónica. O objetivo é perceberem, a olhar para uma «corrida», o que significa a corrente estar **em fase**, **atrasada** ou **adiantada** em relação à tensão. Depois, ligam isso às fórmulas de **X<sub>L</sub>** e **X<sub>C</sub>**.

## A ideia

Cada componente tem o seu tabuleiro, com **duas pistas alinhadas**, lado a lado, como numa pista de atletismo. As duas pistas têm a forma de uma sinusoide e os picos coincidem:

- 🟡 **Tensão V**: o «empurrão» da fonte
- 🔵 **Corrente I**: as cargas a andar

Como as pistas são iguais e estão alinhadas, a posição das bolas mostra logo quem vai à frente:

| Tabuleiro | Em corrente alternada (AC) | Em corrente contínua (DC) |
|---|---|---|
| **Resistência** | As duas bolas andam **lado a lado**: empate, em fase (0°) | A corrente aparece logo |
| **Condensador** | A corrente vai **¼ de onda à frente**: avanço de 90° | Muita corrente no início; depois de carregado, a corrente pára (X<sub>C</sub> = ∞) |
| **Bobine** | A corrente vai **¼ de onda atrás**: atraso de 90° | A corrente sobe devagar; depois a bobine é só um fio (X<sub>L</sub> = 0) |

Regra para memorizar: **CIVIL**
- **C – I – V**: no **C**ondensador, a corrente **I** vem antes da tensão **V**.
- **V – I – L**: na bobine (**L**), a tensão **V** vem antes da corrente **I**.

## Funcionalidades

**Navegação**
- Vê-se **um tabuleiro de cada vez**, pela ordem **Resistência → Condensador → Bobine**.
- Setas grandes no ecrã («◀ anterior» / «seguinte ▶») levam ao painel seguinte ou ao anterior, com uma transição suave da câmara.
- Há botões em baixo para saltar diretamente para um tabuleiro. As teclas ← e → também funcionam.
- A cena pode rodar-se com o rato (ou com o dedo) e aproximar-se com a roda. O botão **«Repor vista»** volta ao ângulo inicial.

**Na cena 3D**
- Uma bandeira com o nome do componente em cada tabuleiro, com o resultado da corrida: «1.º Tensão · 2.º Corrente», «1.º Corrente · 2.º Tensão» ou «Empate».
- Pinos nos picos que acendem quando a bola passa, e o aviso **«Topo!»** quando cada bola chega ao máximo.
- Uma seta entre as duas bolas: **«Corrente ¼ de onda ATRÁS = 90°»** ou **«À FRENTE = 90°»**.
- Um fio com as cargas a mexer ao ritmo da corrente: em AC vão e vêm.
- Um **placard** em cada tabuleiro com:
  - um **display digital da frequência** (0 Hz em DC);
  - um **formulário só desse componente**, em três passos (fórmula → substituição → resultado em destaque) e a corrente:

    | Tabuleiro | Formulário |
    |---|---|
    | Resistência | R = 100 Ω (não depende da frequência) · I = V / R |
    | Condensador | X<sub>C</sub> = 1 / (2π · f · C) → 1 / (2π × 50 × 30×10⁻⁶) → **106 Ω** · I = V / X<sub>C</sub> |
    | Bobine | X<sub>L</sub> = 2π · f · L → 2π × 50 × 0,3 → **94,2 Ω** · I = V / X<sub>L</sub> |

**Comandos na barra lateral**
- Modos **AC** e **DC**.
- **Frequência de 50 Hz a 10 kHz**: as pistas reagem, mostrando mais ondas e uma oscilação mais rápida, e a altura da onda da corrente acompanha a intensidade da corrente.
- Cursores para **R** (10 Ω – 1 kΩ), **L** (1 mH – 1 H) e **C** (100 nF – 1000 µF), com o cálculo de R, X<sub>L</sub>, X<sub>C</sub> e I atualizado em tempo real.
- **«Congelar no topo da tensão»**: para a animação no instante em que a tensão atinge o máximo, para se ver onde está a corrente.
- **«Ligar outra vez»** em DC, para repetir o fecho do interruptor.
- Controlo de velocidade (🐢 / 🐇) e pausa.
- Regra CIVIL e 4 perguntas de autoavaliação.

## 🎬 Vídeo tutorial

[Ver o tutorial (tutorial.mp4)](tutorial.mp4): em 1 minuto e meio mostra como navegar entre tabuleiros, usar os botões de ação e mudar a frequência, R, L e C. O vídeo também aparece na página inicial.

## Estrutura do repositório

```
index.html                    ← página inicial: escolher a versão
corrida-um-tabuleiro.html     ← um tabuleiro de cada vez (recomendada para a aula)
corrida-tres-tabuleiros.html  ← os três tabuleiros juntos (visão geral / síntese)
tutorial.mp4                  ← vídeo tutorial (1 min 32 s), também incorporado na página inicial
tutorial.jpg                  ← imagem de capa do vídeo
README.md
```

As duas animações têm um botão **«← Início»** para voltar à página inicial.

## Como usar

### Abrir diretamente
1. Descarrega os três ficheiros `.html` para a mesma pasta.
2. Abre o `index.html` num navegador recente (Chrome, Edge, Firefox ou Safari).

É preciso **ligação à internet**, porque a biblioteca 3D ([three.js](https://threejs.org/)) e os tipos de letra são carregados a partir da internet.

### Publicar com GitHub Pages
1. Coloca os três ficheiros `.html` na raiz do repositório.
2. Vai a **Settings → Pages**.
3. Em *Source*, escolhe **Deploy from a branch**, depois a branch `main` e a pasta `/ (root)`, e carrega em **Save**.
4. Ao fim de um ou dois minutos, fica tudo disponível:
   - página inicial: `https://<utilizador>.github.io/<repositorio>/`
   - um tabuleiro de cada vez: `…/<repositorio>/corrida-um-tabuleiro.html`
   - três tabuleiros juntos: `…/<repositorio>/corrida-tres-tabuleiros.html`

## Sugestão de exploração na aula

1. **Resistência** (AC): as bolas andam juntas. Porquê «empate»?
2. **Condensador**: carregar em **«Congelar no topo da tensão»** e perguntar: *«Onde está a corrente?»* (já passou o topo: vai à frente).
3. **Bobine**: repetir. A corrente ainda vai a subir: vai atrás.
4. Chegar à regra **CIVIL**.
5. Subir a **frequência** de 50 Hz para 1 kHz e comparar os placards: X<sub>L</sub> aumenta (menos corrente na bobine) e X<sub>C</sub> diminui (mais corrente no condensador).
6. Mudar **L** e **C** e prever o resultado antes de olhar para o placard.
7. Passar a **DC** e ver porque X<sub>L</sub> = 0 e X<sub>C</sub> = ∞ quando f = 0.

## Notas de rigor

- Em AC, a bobine e o condensador são tratados como **ideais**: o desfasamento é exatamente **90°**. Na resistência é **0°**.
- A posição das bolas respeita o desfasamento real: a bola da corrente está ¼ de período atrás (bobine) ou à frente (condensador) da bola da tensão.
- Os valores de X<sub>L</sub>, X<sub>C</sub> e I são calculados com V = 12 V (eficaz).
- A **altura** da onda da corrente usa uma escala comprimida, para nunca sair do ecrã. Os valores exatos estão no placard e na barra lateral.
- O número de ondas visíveis cresce com a frequência numa escala também comprimida: de 50 Hz a 10 kHz a frequência aumenta 200 vezes.
- Em DC, as curvas seguem a forma exponencial correta, com constante de tempo τ = L/R (bobine) e τ = R·C (condensador). A animação mostra-as em câmara lenta.

## Tecnologias

- HTML, CSS e JavaScript num único ficheiro
- [three.js r128](https://threejs.org/) com `OrbitControls`
- Tipos de letra Fredoka, Nunito e Orbitron (Google Fonts)

## Autor

**Prof. Eng. C. Olivares**, professor de Eletricidade e Eletrónica.

## Licença

Escolhe a licença que preferires, por exemplo [MIT](https://choosealicense.com/licenses/mit/) ou [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt), e acrescenta o ficheiro `LICENSE` ao repositório.
