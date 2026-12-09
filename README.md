# Portfólio · Pedro Sarri

Meu portfólio pessoal: projetos, carreira, certificados e contato, num site de uma página só com animações em 3D e efeitos de rolagem.

**Acesse:** https://pedr0sarri.github.io

## Destaques

- **Busto 3D de partículas:** cerca de 36 mil pontos formam um rosto. Ao passar o mouse, as partículas se espalham e depois voltam ao lugar. Ao rolar a página, elas se dispersam.
- **Projetos num celular:** a seção fica fixa na tela enquanto você rola. O celular entra pela lateral e cada projeto aparece na tela dele, com um card de descrição por cima.
- **Linha do tempo animada:** a linha da carreira se desenha conforme a rolagem.
- **Certificados e badges:** os cards entram girando, e os selos giram quando você passa o mouse.
- **Responsivo:** funciona no celular (toque) e respeita a opção de "reduzir movimento" do sistema.

## Tecnologias

- HTML, CSS e JavaScript puro, sem framework e sem etapa de build
- [Three.js](https://threejs.org/) (r128) para a renderização 3D
- `IntersectionObserver` e `position: sticky` para as animações de rolagem

## Como funciona o efeito de partículas

1. **Formato:** a cabeça é descrita por *Signed Distance Functions* (SDF), que combinam elipsoides para o crânio, o rosto, o nariz, os olhos e os ombros. Pontos aleatórios são "puxados" até a superfície usando o gradiente da SDF, então nenhum modelo 3D externo é necessário.
2. **Interação:** a cada quadro, um raio sai da câmera na direção do mouse. Partículas próximas desse raio recebem uma força que as empurra para fora.
3. **Retorno:** cada partícula se comporta como se estivesse presa a uma mola com amortecimento (`vel = vel * 0.86 + força`), por isso volta suavemente à posição original.

Parâmetros fáceis de ajustar no `index.html`:

| Variável | O que muda |
|---|---|
| `R` | raio da área afetada pelo mouse |
| `.05` em `f=(1-q/R)**2*.05` | força do espalhamento |
| `.03` na mola | velocidade de retorno |
| `N` | quantidade de partículas |

## Rodar localmente

```bash
git clone https://github.com/Pedr0Sarri/Pedr0Sarri.github.io.git
cd Pedr0Sarri.github.io
python -m http.server 8000
# abra http://localhost:8000
```

## Personalizar

Todo o conteúdo fica em arrays no fim do `index.html`:

- `projects`: projetos (nome, descrição, tags, link e a tela que aparece no celular)
- `steps`: etapas da linha do tempo da carreira

Os certificados e as seções "Sobre" e "Ferramentas" estão direto no HTML.

## Contato

- LinkedIn: [pedro-nishida](https://www.linkedin.com/in/pedro-nishida-8168a3359)
- E-mail: phnsarri@gmail.com
- GitHub: [Pedr0Sarri](https://github.com/Pedr0Sarri)
