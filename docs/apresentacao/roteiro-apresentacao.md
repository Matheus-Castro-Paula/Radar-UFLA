# Roteiro da apresentação final — Radar UFLA

> Versão para até 10 minutos | Slides: [`radar-ufla-apresentacao-final.pdf`](radar-ufla-apresentacao-final.pdf), 16 slides | Vídeo: [YouTube](https://youtu.be/gRtS06lJZq0) | Seção 12 do Trabalho Prático

**Meta: 9 minutos** (mínimo 7, máximo 10). As falas somam cerca de 850 palavras, umas 6 min 30 s a 130 palavras por minuto. O resto é navegação no GitHub e ações da demonstração.

## 1. Tempo por bloco

| Bloco | Item da seção 12.3 | Slides | Duração | Termina em | Tela |
| --- | --- | --- | --- | --- | --- |
| 1 | Identificação do grupo e do projeto | 1 | 0:20 | 0:20 | Câmera em destaque e slide |
| 2 | Problema e justificativa da solução | 2 e 3 | 0:45 | 1:05 | Slides |
| 3 | Documentação e organização do repositório | 4 | 0:50 | 1:55 | Slide por 5 s, depois GitHub |
| 4 | Requisitos e funcionalidades priorizadas | 5 | 0:30 | 2:25 | Slide |
| 5 | Modelos, decisões, padrão e arquitetura | 6 a 9 | 2:00 | 4:25 | Slides; GitHub por 5 s no slide 9 |
| 6 | Scrum e evolução do projeto | 10 | 0:30 | 4:55 | Slide; GitHub Project por 5 s |
| 7 | Execução e demonstração | 11 | 2:10 | 7:05 | Aplicação |
| 8 | Testes e resultados | 12 e 13 | 0:50 | 7:55 | Slides; evidências no GitHub por 5 s |
| 9 | Uso de IA | 14 | 0:30 | 8:25 | Slide |
| 10 | Limitações e considerações finais | 15 e 16 | 0:40 | 9:05 | Slides; câmera em destaque no fim |

**Se o ensaio passar de 9 min 30 s**, corte nesta ordem: o slide 13 fica só com a última frase (−15 s); o slide 7 fica com a primeira e a terceira frases (−10 s); a digitação do cadastro sai na edição (−15 s); as idas ao GitHub dos blocos 5 e 6 saem (−10 s).

**Se ficar abaixo de 7 minutos**, fale mais devagar e deixe o GitHub e a aplicação mais tempo na tela.

Para caber no tempo, prefira uma só pessoa apresentando. Se dividirem, troquem só entre blocos, e cada um aparece na câmera enquanto fala.

## 2. Falas

### Bloco 1 · Identificação (0:00–0:20)

Slide 1, com a câmera em destaque.

> Olá! Somos o Grupo D de Engenharia de Software, do professor Johnatan Oliveira. Eu sou [nome] e apresento o Radar UFLA, uma aplicação web de achados e perdidos do campus. A equipe está no slide, e o que mostramos corresponde à tag versao-final.

### Bloco 2 · Problema e solução (0:20–1:05)

Slide 2.

> O problema: todo dia, objetos são perdidos e achados no campus, mas os avisos se espalham em grupos de WhatsApp por curso, murais e boca a boca. Quem perdeu não sabe onde procurar, quem achou não sabe a quem avisar, e muitos itens nunca voltam.

Slide 3.

> A solução: um feed público com duas abas, Achados e Perdidos. Qualquer pessoa consulta e filtra; para publicar ou ver o contato, é preciso entrar. A LGPD vem desde o projeto: documento nunca aparece com foto, e a API recusa CPF no texto.

### Bloco 3 · Documentação (1:05–1:55)

Slide 4 por 5 segundos. Depois, no GitHub: README (rolar até a seção 3), pasta `docs/` e a seção 7 de `requisitos.md`.

> Toda a documentação está no repositório. O README é a porta de entrada: problema, equipe, como executar e como testar. Na pasta docs ficam requisitos, modelagem, decisões, padrões, arquitetura, testes, os oito relatórios de sprint, o registro de IA e estes slides. E tudo é rastreável: a regra de LGPD, a RN-04, vai da issue 25 ao ADR-03, ao RegraLGPDHandler e aos testes CT-07, CT-10 e CT-14.

### Bloco 4 · Requisitos (1:55–2:25)

Slide 5.

> São 14 requisitos funcionais, 6 não funcionais e 5 regras de negócio. O núcleo, com login, vitrine, publicação com fotos, gestão do anúncio e LGPD, está atendido e testado; seis itens ficaram parciais e dez são trabalho futuro. Como pede o capítulo 3, o requisito não funcional tem métrica: busca abaixo de 800 milissegundos, e o teste mediu 8,5.

### Bloco 5 · Modelos, decisões, padrão e arquitetura (2:25–4:25)

Slides 6 a 9, cerca de 30 segundos cada.

Slide 6.

> Na modelagem, seguimos o capítulo 4: UML como esboço, em Mermaid, versionada com o código. São casos de uso, sequência, classes e ER. A sequência da publicação foi desenhada na Sprint 3, antes do código: engenharia avante. E a modelagem revelou campos que faltavam no banco, que viraram migrations.

Slide 7.

> Na Sprint 4, aplicamos o capítulo 5. O controller de login misturava HTTP, validação, banco, bcrypt e JWT. No módulo de anúncios, o controller só trata HTTP e o AnuncioService concentra as regras: mais coesão, menos acoplamento. São nove decisões registradas como ADR, e a refatoração do login ficou como pendência, a M-01.

Slide 8.

> Na Sprint 5, as validações estavam duplicadas na criação e na edição. Descartamos o Strategy, do capítulo 6, porque havia uma sequência de regras, e não um algoritmo a escolher, e adotamos Chain of Responsibility. Doze cenários deram o mesmo resultado antes e depois, e duas regras novas entraram sem mexer no service.

Slide 9. No meio da fala, mostrar por 5 segundos o diagrama de contêineres de `arquitetura.md`.

> A arquitetura, do capítulo 7, é cliente-servidor: um front-end estático consome uma API em Node e Express, organizada em camadas, cada uma chamando só a de baixo, com o MySQL e as fotos em volumes Docker. Microsserviços não compensariam com domínio pequeno e uma única equipe, como registra o ADR-05.

### Bloco 6 · Scrum (4:25–4:55)

Slide 10. Durante a fala, mostrar por 5 segundos o quadro do GitHub Project.

> Usamos Scrum adaptado à disciplina: oito sprints, cada uma com backlog, revisão, retrospectiva e tag. O backlog fica no GitHub Project, com 43 issues e 26 pull requests. Como no capítulo 2, história não concluída volta ao backlog: o login ficou pendente nas Sprints 1 e 2 e saiu na 3.

### Bloco 7 · Demonstração (4:55–7:05)

Slide 11 por 3 segundos; depois só a aplicação em `http://localhost:8000`.

1. **15 s.** Sem login: alternar as abas, buscar "garrafa" e filtrar o local "Biblioteca".
   > Sem login, vejo as duas abas, busco e filtro sem recarregar a página.
2. **10 s.** Abrir o card da garrafa.
   > O modal mostra fotos e descrição; o contato só aparece para quem entra na conta.
3. **25 s.** Cadastrar a conta B e entrar. Na edição, acelere ou corte a digitação.
   > Crio uma conta e entro: a senha é gravada com bcrypt, e a API devolve um token JWT.
4. **35 s.** Publicar um achado: "Molho de chaves com chaveiro azul", Objeto pessoal, Bloco 3, data e hora de hoje, descrição curta e duas fotos.
   > Publico um achado com local, data, descrição de até 200 caracteres e duas fotos, e ele já aparece na vitrine.
5. **15 s.** Num novo anúncio, escrever na descrição `Achei a carteira, CPF 123.456.789-09` e tentar publicar.
   > Com um CPF no texto, a publicação é barrada. A API também recusa, como mostram os testes do M-05.
6. **10 s.** Abrir o anúncio da garrafa, publicado pela conta A.
   > Logado, vejo o e-mail de quem publicou, nunca o telefone.
7. **20 s.** No card do molho de chaves: Editar, remover uma foto e salvar; depois Marcar como Resolvido e confirmar.
   > No meu anúncio, edito e marco como resolvido, sempre com confirmação, e ele sai da vitrine. Só o autor vê esses botões.

### Bloco 8 · Testes (7:05–7:55)

Slide 12. No meio da fala, mostrar por 5 segundos a seção 2 de `evidencias-testes.md`.

> Nos testes, o plano tem 14 casos ligados aos requisitos, e a suíte com Jest e Supertest roda em contêiner, com banco isolado. Resultado: 60 de 60 testes aprovados, 92% das linhas cobertas, nenhuma violação de acessibilidade no axe-core e a vitrine em 8,5 milissegundos.

Slide 13.

> Pelo capítulo 8, nossa pirâmide é forte na integração e fraca na unidade, e isso está registrado. Usamos valor-limite: três fotos passam e quatro não; 200 caracteres passam e 201 não. E aprendemos que cobertura não prova correção: um defeito foi achado na revisão de código, não nos testes.

### Bloco 9 · Uso de IA (7:55–8:25)

Slide 14.

> Usamos IA com transparência, registrada em uso-de-ia.md, principalmente o Claude Code como agente no repositório. Antes, escrevemos as regras no AGENTS.md e na pasta .harness: LGPD, segredos e camadas que não podem ser quebrados. É o que o capítulo 7 recomenda para a era da IA. E a revisão humana corrigiu erros da IA antes do merge.

### Bloco 10 · Limitações e encerramento (8:25–9:05)

Slide 15.

> Como limitações, ficaram parciais os papéis de administrador, o filtro por período, a busca que ignora acentos e parte da segurança, como o HTTPS. Não implementamos painel do usuário, comentários, denúncias, match e expiração. Tudo está justificado no relatório de testes e no backlog.

Slide 16, com a câmera em destaque.

> Para fechar: o Radar UFLA vai do problema à evidência, com cada requisito rastreável até o código e o teste. Repositório, tag, slides e vídeo estão no README. Obrigado!

## 3. Preparação antes de gravar

- **Ambiente.** Em `API/Back-End`, com o `.env` preenchido (`DB_PASSWORD`, `JWT_SECRET` e `DB_TEST_PASSWORD`), rode `docker compose up -d --build`. Na raiz do repositório, rode `python -m http.server 8000 --directory API/Front-End`. Confira que `http://localhost:8000` abre a vitrine.
- **Dados.** Cadastre a conta A e publique seis anúncios com fotos reais (JPG, PNG ou WEBP, até 5 MB) e senhas só de teste:
  - Achados: "Garrafa térmica azul" (Objeto pessoal, Biblioteca Central, 2 fotos), "Carteirinha de estudante" (Documento, Pavilhão 2, sem foto) e "Calculadora científica" (Eletrônico, Bloco 3, sala 12).
  - Perdidos: "Fone de ouvido bluetooth preto" (Eletrônico, Restaurante Universitário), "Caderno de Cálculo I" (Material acadêmico, Pavilhão 1) e "Guarda-chuva vermelho" (Outro, Ginásio, sem foto).
  - A conta B é criada ao vivo no passo 3. Separe duas fotos de um molho de chaves para o passo 4.
- **Abas, nesta ordem.** Slides em modo apresentação; [README](https://github.com/Matheus-Castro-Paula/Radar-UFLA); [`docs/`](https://github.com/Matheus-Castro-Paula/Radar-UFLA/tree/main/docs); [`requisitos.md`](https://github.com/Matheus-Castro-Paula/Radar-UFLA/blob/main/docs/requisitos/requisitos.md); [`arquitetura.md`](https://github.com/Matheus-Castro-Paula/Radar-UFLA/blob/main/docs/arquitetura/arquitetura.md); [GitHub Project](https://github.com/users/Matheus-Castro-Paula/projects/2); a aplicação; [`evidencias-testes.md`](https://github.com/Matheus-Castro-Paula/Radar-UFLA/blob/main/docs/testes/evidencias-testes.md).
- **Gravação.** Tela em 1920×1080 (o OBS Studio grava tela e câmera juntas). Câmera no canto superior direito, com uns 20% da largura. Zoom de 125% no navegador, favoritos escondidos, modo não perturbe e microfone de headset. Gravar por blocos facilita refazer um trecho; cortes não podem esconder falhas da versão.

## 4. Checklist da entrega (seção 12)

1. [ ] Commit do PDF e deste roteiro em `docs/apresentacao/`, junto com as correções de documentação.
2. [ ] Gravar o vídeo sobre esse commit.
3. [ ] Publicar no YouTube como público ou não listado e abrir o link numa janela anônima.
4. [ ] Pôr no README o link do vídeo (seção 1) e o dos slides (seção 9). É o único commit depois da gravação.
5. [ ] Criar e enviar a tag: `git tag -a versao-final -m "Entrega final"` e depois `git push origin versao-final`.
6. [ ] Conferir sem login o repositório, a tag, o GitHub Project e o vídeo.
7. [ ] Enviar os links (repositório, tag e vídeo) na tarefa "Integração de conteúdos" do UFLA Virtual até 30/11/2026, 23:59.

## Apêndice · Paralelos com a disciplina citados na fala

| Slide | Capítulo do material | Conceito | No Radar UFLA |
| --- | --- | --- | --- |
| 5 | 3 · Engenharia de requisitos | RNF com métrica verificável | RNF-02 pede menos de 800 ms; o CT-13 mediu 8,5 ms |
| 6 | 4 · Modelos | UML como esboço; engenharia avante | Mermaid no `modelagem.md`; sequência desenhada antes do código |
| 7 | 5 · Princípios de projeto | Coesão, acoplamento e responsabilidade única | `authController` (antes) × `AnuncioService` (depois) |
| 8 | 6 · Padrões de projeto | Strategy, Template Method, *design for change* × complexidade | ADR-04: Strategy descartado; Template Method como melhoria M-07 |
| 9 | 7 · Arquitetura | Camadas; quando não usar microsserviços | `arquitetura.md` e ADR-05 |
| 10 | 2 · Processos | Revisão do sprint e retorno ao backlog | Login pendente nas Sprints 1 e 2, entregue na 3 |
| 12 e 13 | 8 · Testes | Pirâmide, valor-limite, cobertura | `evidencias-testes.md` e `tests/anuncios.test.js` |
| 14 | 7 · Arquitetura na era da IA | Fronteiras e arquivo de regras para a IA | `AGENTS.md` e `.harness/` |
