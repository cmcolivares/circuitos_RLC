# A corrida da tensão e da corrente ⚡

Animação 3D interativa que mostra, de forma simples e visual, como se comportam a **resistência**, a **bobine** e o **condensador** quando são percorridos por corrente **alternada (AC)** e **contínua (DC)**.

Foi pensada para alunos do 10.º ano (≈15 anos), nomeadamente dos cursos profissionais de eletricidade e eletrónica. O objetivo é que percebam, sem fórmulas, o que significa a corrente estar **em fase**, **atrasada** ou **adiantada** em relação à tensão.

## A ideia

Duas esferas correm sobre uma pista em forma de onda, como numa montanha-russa:

- 🟡 **Tensão V**: o «empurrão» da fonte
- 🔵 **Corrente I**: as cargas a andar

Há três pistas, uma por componente:

| Componente | Em corrente alternada (AC) | Em corrente contínua (DC) |
|---|---|---|
| **Resistência** | As duas esferas andam **juntas** (em fase, 0°) | A corrente aparece logo, toda de uma vez |
| **Bobine** | A corrente vai **¼ de onda atrás** (atraso de 90°) | A corrente sobe devagar; depois a bobine é só um fio |
| **Condensador** | A corrente vai **¼ de onda à frente** (avanço de 90°) | No início passa muita corrente; depois o condensador enche e a corrente pára |

Regra para memorizar: **CIVIL**
- **C – I – V**: no **C**ondensador, a corrente **I** vem antes da tensão **V**.
- **V – I – L**: na bobine (**L**), a tensão **V** vem antes da corrente **I**.

## Funcionalidades

- Cena 3D que se roda com o rato (ou com o dedo) e se aproxima com a roda do rato
- Modos **AC** e **DC**
- Botão **«Congelar no topo da tensão»**: para a animação no instante em que a tensão atinge o máximo, para se ver onde está a corrente
- Botão **«Ligar outra vez»** em DC, para repetir o fecho do interruptor
- Controlo de velocidade (🐢 / 🐇) e pausa
- Cargas a mexer no fio de cada plataforma, ao ritmo da corrente (em AC vão e vêm)
- Barra lateral com todos os comandos, explicação curta de cada componente, regra CIVIL e 4 perguntas de autoavaliação
- Funciona em computador, tablet e telemóvel

## Como usar

### Abrir diretamente
1. Descarrega o ficheiro `index.html`.
2. Abre-o num navegador recente (Chrome, Edge, Firefox ou Safari).

É preciso **ligação à internet**, porque a biblioteca 3D ([three.js](https://threejs.org/)) é carregada a partir de uma CDN.

### Publicar com GitHub Pages
1. Coloca o `index.html` na raiz do repositório.
2. Vai a **Settings → Pages**.
3. Em *Source*, escolhe a branch `main` e a pasta `/ (root)`.
4. Ao fim de um ou dois minutos, a animação fica disponível em `https://<utilizador>.github.io/<repositorio>/`.

## Sugestão de exploração na aula

1. Em **AC**, carregar em **«Congelar no topo da tensão»** e perguntar: *«Onde está a corrente na bobine? E no condensador?»*
2. Comparar as três pistas e chegar à regra **CIVIL**.
3. Passar a **DC**, carregar em **«Ligar outra vez»** e observar qual corrente aparece logo, qual sobe devagar e qual acaba por parar.
4. Responder às perguntas da secção «Testa-te».

## Notas de rigor

- Em AC, os componentes são tratados como **ideais**: o desfasamento entre tensão e corrente é exatamente **90°** na bobine e no condensador, e **0°** na resistência.
- Em DC, as curvas seguem a forma exponencial correta, com constante de tempo τ: **i = I·(1 − e^(−t/τ))** na bobine e **i = I·e^(−t/τ)** no condensador.
- A amplitude da corrente está normalizada (as esferas atingem a mesma altura) para que a comparação se centre no **tempo**, ou seja, em quem chega primeiro ao topo.

## Tecnologias

- HTML, CSS e JavaScript num único ficheiro
- [three.js r128](https://threejs.org/) com `OrbitControls`
- Tipos de letra Fredoka e Nunito (Google Fonts)

## Autor

Carlos Olivares, professor de Eletricidade e Eletrónica.

## Licença

Escolhe a licença que preferires, por exemplo [MIT](https://choosealicense.com/licenses/mit/) ou [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt), e acrescenta o ficheiro `LICENSE` ao repositório.
