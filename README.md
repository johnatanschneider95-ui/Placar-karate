# Placar de Karatê (Kumite)

Placar digital para lutas de kumite, em um único arquivo HTML (sem dependências, sem build).

## Recursos
- Cards AKA (vermelho) e AO (azul) com cronômetro central
- Pontos: +1 Yuko, +2 Waza-ari, +3 Ippon, −1 ponto
- Senshu automático no primeiro ponto (pode desmarcar ou trocar)
- Punições C1, C2, C3, HC e HAN (Hansoku encerra a luta e pode ser desfeito)
- Fim automático com 8 pontos de diferença ou ao acabar o tempo (buzzer)
- Tempo da luta ajustável por pop-up
- Trocar lados AKA/AO e nova luta (zera placar e nomes)
- Nome do atleta, clube (padrão: Instituto Gerando Unidade) e título da luta editáveis
- Layout responsivo: celular deitado mantém AKA | cronômetro | AO

## Como usar
Abra o `index.html` no navegador. Espaço inicia/pausa a luta.

## Publicar no GitHub Pages
1. Suba `index.html` e `README.md` para um repositório.
2. Em Settings → Pages, escolha a branch `main` e a pasta `/ (root)`.
3. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.
