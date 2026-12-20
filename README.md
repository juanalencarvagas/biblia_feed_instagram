# Bíblia Feed 5.1 — Feed de layouts variados estilo Instagram

Leitor bíblico pessoal que abre no navegador, mas roda em um servidor Python local **sem instalar bibliotecas adicionais**.

<p align="center">
  <img src="assets/screenshot.png" alt="Prévia do Bíblia Feed" width="760">
</p>

## Iniciar (macOS / Windows / Linux)

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone https://github.com/juanalencarvagas/biblia_feed_instagram.git
   cd biblia_feed_instagram
   ```
2. Execute o servidor:
   - **macOS / Linux**: `python3 app.py`
   - **Windows**: `python app.py`
3. Abra `http://127.0.0.1:8765` no navegador (ou aguarde a aba abrir automaticamente).
4. Para encerrar: pressione `Ctrl+C` no terminal.

## Primeira execução

Na primeira inicialização o app tenta baixar as traduções abaixo. Depois disso, os arquivos ficam guardados na pasta do projeto.

## Fontes das traduções

| Idioma | Tradução | Licença | Arquivo local | Fonte |
|---|---|---|---|---|
| Português (texto principal) | Almeida Corrigida Fiel (ACF) | Não verificada pelo projeto-fonte (uso pessoal/local) | `almeida-corrigida-fiel.json` | [thiagobodruk/bible](https://github.com/thiagobodruk/bible/blob/master/json/pt_acf.json) (`pt_acf.json`) |
| Espanhol (padrão no rodapé) | Reina-Valera 1909 | Domínio público | `reina-valera-1909.json` | [scrollmapper/bible_databases](https://github.com/scrollmapper/bible_databases) (`SpaRV.json`, licença MIT do repositório) |
| Inglês | King James Version (KJV) | Domínio público | `kjv.json` | [midvash/bible-data](https://github.com/midvash/bible-data/tree/main/versions/en/kjv) |
| Francês | Louis Segond 1910 | Domínio público | `louis-segond-1910.json` | [midvash/bible-data](https://github.com/midvash/bible-data/tree/main/versions/fr/lsg) |

Notas sobre as fontes:

- **Português (ACF):** nome no índice da fonte: *Almeida Corrigida e Revisada Fiel* (`pt_acf`), do repositório [thiagobodruk/bible](https://github.com/thiagobodruk/bible). Esse projeto licencia (MIT) apenas a estrutura dos arquivos; os direitos de cada texto bíblico continuam com seus detentores e ele não verificou o status de cada versão. Por isso o app é de uso pessoal/local; se for publicar ou distribuir, confira a licença da ACF antes.
- **Tratamento do texto:** ao baixar, o app remove o espaço antes da pontuação que vem na fonte da ACF (ex.: `Senhor ,` vira `Senhor,`). O texto bíblico em si não é alterado.
- **Numeração:** a ACF tem um versículo a mais que as demais traduções em Juízes 5, 1 Samuel 20, 1 Reis 22 e 3 João 1. Nesses capítulos, o último versículo do texto em português pode não corresponder ao do bloco comparativo (ES/EN/FR).
- **Espanhol:** a Reina-Valera 1909 mantém a grafia da época (ex.: "fué", "vió"). A RVR 1960, mais comum, tem direitos autorais e não é usada.
- **Troca de fonte:** para mudar uma tradução, altere `DATA_*` e `SOURCES_*` em `app.py` e apague o arquivo `.json` correspondente; ele será baixado de novo na próxima execução.

## O que há nesta versão

- Layout inspirado no Instagram Web.
- Menu lateral, stories bíblicos e sugestões na barra direita.
- **Feed com posts variados**: o visual muda de card para card para parecer mais orgânico.
- O texto central do versículo continua no estilo visual da versão 2.
- Rodapé com **tradução comparativa** do mesmo trecho, com seletor **ES / EN / FR** (espanhol Reina-Valera 1909 por padrão; inglês KJV; francês Louis Segond 1910).
- Pesquisa bíblica, salvos, compartilhamento e reflexões pessoais.
- Layout responsivo para telas menores.

## Observações

- Os retratos de personagens são representações artísticas.
- O app é pessoal/local: não há contas reais, curtidas compartilhadas ou comentários públicos.
- Se uma tradução comparativa (ES, EN ou FR) não puder ser baixada na primeira vez, o app continua funcionando em português e mostra um aviso no bloco de comparação. Já o texto em português é obrigatório na primeira execução.

## Melhorias da versão 4.0
- Seis composições visuais diferentes: fotografia, editorial de papel, carrossel com slides navegáveis, retrato dividido, colagem e card de destaque.
- Fotos opcionais carregadas pela internet (Unsplash) com fundo local de reserva.
- Sem caixa de anotações/reflexões: removida.
- O texto Almeida Corrigida Fiel permanece no centro dos cards e a KJV abaixo de cada post.
- Os cards se ajustam ao texto, evitando a rolagem interna dos versículos.


## Atualização 5.0
- Cards com altura natural para não cortar passagens longas.
- Seleção automática de fotos temáticas a partir de palavras como orvalho, chuva, mar, floresta e fogo; carregadas via Unsplash quando há conexão.
- Quando não há foto disponível, os cards mantêm fundo ilustrativo local.
- Incluído `PROMPT_MESTRE_BIBLIA_FEED_4.md` na raiz do projeto.


## Versão 5.1

- Número da versão aparece no rodapé lateral, acima do feed em celulares e em Minha leitura.
- Dez ilustrações temáticas SVG locais acompanham a instalação, escolhidas por palavras do trecho.
- Imagens de personagens genéricos foram removidas dos cards de retrato, colagem e carrossel para evitar ilustrar indevidamente o texto.
- Mesmo sem internet, cada card dispõe de ilustração temática local.
- Identificador discreto de versículo (`v1`, `v2`, ...) no início de cada trecho nos cards.
- Navegação direta para o próximo capítulo no rodapé do último card da leitura.
- Botão **Negrito nas palavras-chave** (acima do feed) liga/desliga o destaque em negrito de substantivos e nomes próprios, para facilitar a leitura; a escolha fica salva no navegador.
- **Login opcional com Google** no canto superior direito (perfil). Fica oculto até você preencher `GOOGLE_CLIENT_ID` no início do bloco "Login opcional" em `app.js`. Crie o ID em Google Cloud Console → APIs e serviços → Credenciais → ID do cliente OAuth (aplicativo da Web) e adicione a origem em "Origens JavaScript autorizadas" (ex.: `http://localhost:8765`). Em telas estreitas (onde o perfil lateral some), o login fica num botão redondo acima do feed. O login só mostra nome e foto neste navegador; nada é enviado a servidor do projeto.

## Direitos autorais

© 2026 Juan Alencar e Silva. Todos os direitos reservados. Você pode copiar, mas cite a fonte: **Bíblia Feed — Juan Alencar e Silva**.
