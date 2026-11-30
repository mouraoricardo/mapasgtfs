# Mapas de autocarro

Formas escondidas nos percursos da Carris, encontradas a partir do GTFS.
Quatro minisites estáticos publicados num Worker da Cloudflare em **https://mapas.loungeapex.pt** (também em https://carris-mapas.bebeaguajabot.workers.dev).

| Minisite | Caminho | O que mostra |
|---|---|---|
| O Zodíaco da Carris | `/zodiaco/` | 12 carreiras cujas **paragens** desenham as constelações do zodíaco |
| Portugal de autocarro | `/portugal/` | O percurso com a forma de Portugal continental, da Madeira, de Porto Santo e das 9 ilhas dos Açores |
| Lisboa, freguesia a freguesia | `/freguesias/` | A carreira "gémea" de cada uma das 24 freguesias e a melhor carreira "da casa" |
| Monumentos de autocarro | `/monumentos/` | O percurso que desenha a silhueta de 12 monumentos de Lisboa |

Cada página tem ligação de volta à página de entrada (`/`) e um endereço por item (por exemplo `/freguesias/#arroios`, `/monumentos/#ponte-25-de-abril`).

---

## Resultados principais

**Zodíaco:** Carneiro 742 · Touro 208 · Gémeos 32B · Caranguejo 731 · Leão 207 · Virgem 31B · Balança 202 · Escorpião 730 · Sagitário 768 · Capricórnio 794 · Aquário 12E · Peixes 705

**Portugal:** Continente 65B · Madeira 67B · Porto Santo 13B · São Miguel 37B · Terceira 19B · Pico 51E · São Jorge 774 · Faial 61B · Santa Maria 58B · Graciosa 706 · Flores 22B · Corvo 718

**Freguesias:** só em Arroios a gémea (17B) passa mesmo dentro da freguesia (87% do percurso). Melhores encaixes: São Vicente (58B), Carnide (22B), Olivais (706), São Domingos de Benfica (55B).

**Monumentos:** Padrão dos Descobrimentos no elétrico 28E, Ponte 25 de Abril na 701, Elevador de Santa Justa na 770. Mais fracos: Arco da Rua Augusta e Basílica da Estrela.

---

## Método

Comum a todos: cada carreira só pode ser usada uma vez por minisite (atribuição ótima com o algoritmo húngaro, `scipy.optimize.linear_sum_assignment`).

### Zodíaco (pontos)
- Estrelas: traçado das constelações do [d3-celestial](https://github.com/ofrohn/d3-celestial), em projeção gnómica e espelhado como se vê o céu.
- Paragens: todas as paragens de todos os percursos de cada carreira, fundindo as que estão a menos de 40 m entre si.
- Ajuste: as duas estrelas mais afastadas vão para duas paragens com pelo menos 1,5 km entre si; as restantes ficam na paragem mais próxima (sem repetir paragens) e o ajuste é afinado por mínimos quadrados (rotação, escala e translação).
- Nota: RMS da distância estrela → paragem, em metros.

### Portugal, freguesias e monumentos (linhas)
- Candidatos: 396 (cada percurso `shape_id` de ida, volta ou circulação, mais cada carreira com todos os percursos juntos).
- Contorno e percurso são reamostrados, centrados e postos à mesma escala; 12 rotações iniciais afinadas com ICP (sem espelhar).
- Nota: distância média nos dois sentidos (chamfer simétrico), em percentagem do raio do contorno.
- Monumentos: o percurso pode ainda ser esticado num dos eixos, até 1,5×.
- Freguesias: a "da casa" é a melhor entre os percursos com pelo menos 40% da extensão dentro da freguesia (pode repetir).

---

## Dados

| Fonte | Uso | Notas |
|---|---|---|
| GTFS Carris | percursos e paragens | Plano de inverno 2025 (serviço de 01/09 a 01/12/2025), cópia pública em `hugomcruz/carris-gtfs-loader` |
| [d3-celestial](https://github.com/ofrohn/d3-celestial) | constelações | `constellations.lines.json` |
| [Natural Earth](https://www.naturalearthdata.com/) 1:10 m | Portugal, Madeira, Açores | domínio público |
| CAOP (DGT) | limites das freguesias | cópia GeoJSON em `nmota/caop_GeoJSON`, convertida de PT-TM06 (EPSG:3763) para WGS84 |
| Silhuetas próprias | monumentos | desenhadas à mão em `monumentos_shapes.py` |

---

## Estrutura

```
carris-mapas/
├── wrangler.jsonc          # Worker com static assets + mapas.loungeapex.pt + workers.dev
└── public/                 # o que é publicado
    ├── index.html          # página de entrada
    ├── zodiaco/index.html  # dados embutidos no HTML
    ├── portugal/   index.html + ilhas.json
    ├── freguesias/ index.html + freg.json
    └── monumentos/ index.html + mon.json
```

Os scripts de análise (Python 3: numpy, scipy, shapely, pyproj) ainda não estão neste repositório:

| Script | Gera |
|---|---|
| `match.py` + `build.py` | `zodiaco/index.html` |
| `islands.py` + `export_isl.py` | `ilhas.json` |
| `freg.py` + `export_freg.py` | `freg.json` |
| `mon.py` + `export_mon.py` | `mon.json` |
| `monumentos_shapes.py` | silhuetas dos monumentos |

Esperam os dados em `/home/claude/data/` (`gtfs/`, `sky/`, `geo/`, `freg/`): ajustar a variável `D` no topo de cada um.

---

## Publicar

```bash
npx wrangler login      # só na primeira vez
npx wrangler deploy
```

O `custom_domain` cria o registo DNS e o certificado; `"workers_dev": true` mantém também o endereço `*.workers.dev`.

## Atualizar com um GTFS novo

1. Pôr o GTFS novo em `data/gtfs/`.
2. Correr `match.py` + `build.py`, e os pares `islands`/`export_isl`, `freg`/`export_freg`, `mon`/`export_mon`.
3. Copiar os `.json` e `.html` gerados para `public/` e fazer `npx wrangler deploy`.

As carreiras escolhidas podem mudar com o GTFS.

## Problemas conhecidos

- Na rede da Carris o domínio pode não resolver (DNS interno com NXDOMAIN em cache, ou filtro de domínios recentes): pedir exceção para `mapas.loungeapex.pt` ou `*.loungeapex.pt`, ou usar o endereço `workers.dev`.
- As carreiras de bairro (B) têm percursos circulares e por isso ganham com facilidade nos contornos fechados.
