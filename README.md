# Guardiã das Araucárias

Jogo 3D estilizado (*low-poly*) em terceira pessoa no qual o jogador controla uma **Gralha-Azul** (*Cyanocorax caeruleus*) em uma missão ecológica de reflorestamento da Mata Atlântica com Araucárias no Sul do Brasil.

Desenvolvido como uma aplicação web estática em arquivo único (`index.html`), sem dependências de *build* ou *assets* externos, pronto para rodar localmente ou publicar no **GitHub Pages**.

---

## Gameplay e Loop Principal

1. **Coletar pinhões:** Voe ou caminhe pelo cenário para localizar e apanhar **pinhões** caídos com o bico.
2. **Plantar em solo fértil:** Leve o pinhão até uma mancha de terra escura arada e enterre a semente.
3. **Buscar água:** Dirija-se ao lago central para encher o bico com água.
4. **Regar e fazer crescer:** Retorne ao canteiro plantado e regue a semente para iniciar o crescimento procedural em **4 estágios** (broto, muda jovem, árvore em crescimento e Araucária adulta com copa em candelabro/taça).
5. **Revitalização:** Cada Araucária concluída atualiza o contador, adiciona flores ao redor do tronco, libera novo pinhão bônus e, ao atingir **5 / 5** árvores, exibe a tela final com dados históricos, ecológicos e links de referência sobre a Gralha-Azul.

---

## Controles

| Comando | Ação |
| :--- | :--- |
| `W / A / S / D` ou `Setas` | Mover para frente/trás e virar suavemente |
| `Espaço` | Bater as asas para ganhar altitude (soltar no ar ativa o planeio suave) |
| `Shift` | Mergulho rápido no ar ou corrida leve no chão |
| `E` ou `Clique Esquerdo` | Ação contextual (pegar pinhão, plantar, coletar água ou regar) |
| `Mouse` | Girar câmera orbital (clique na tela para *Pointer Lock* ou arraste com o botão esquerdo) |
| `'` (Apóstrofo) | Abre ou fecha o terminal estilo Linux no jogo |

---

## Terminal Oculto (`'`)

Pressionar a tecla de apóstrofo (`'`) abre o console `gralha@araucaria-os` e pausa a movimentação da ave enquanto você digita:

* `help` — Lista os comandos disponíveis.
* `reflorestar /all` — Amadurece todas as Araucárias imediatamente, revitaliza os arredores e dispara a tela final.
* `status` — Exibe a contagem de árvores, o estado atual do bico e as coordenadas da ave.
* `clear` — Limpa o histórico do terminal.

---

## Arquitetura e Tecnologias

* **Three.js (`0.170.0` via ES Modules / `importmap`):** Utiliza `WebGPURenderer` com inicialização assíncrona (`await renderer.init()`) e *fallback* automático para **WebGL2**, além de *Tone Mapping* ACES Filmic, sombras suavizadas (`PCFSoftShadowMap`) e névoa `FogExp2`.
* **HTML5 e CSS3:** Estrutura em arquivo único (`index.html`) com HUD minimalista, dicas contextuais dinâmicas, terminal emulado e tela final rolável.
* **Modelagem e Terreno Procedurais:** Todos os modelos (Gralha-Azul articulada, pinhões, solo fértil e Araucárias) usam geometrias primitivas com `MeshStandardMaterial` (`flatShading: true`). O relevo usa função matemática determinística (`getTerrainHeight(x, z)`) compartilhada por terreno, entidades, física da ave e colisão da câmera, enquanto rochas e gramas usam `InstancedMesh`.

---

## Como Executar Localmente

Como o projeto usa ES Modules, sirva o arquivo via HTTP em vez de abri-lo diretamente pelo protocolo `file://`:

1. Salve o código do jogo como `index.html` na pasta do projeto.
2. Abra o terminal na pasta do arquivo e inicie um servidor local:
   ```bash
   python3 -m http.server 8000
