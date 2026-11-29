
# Entrega de marco — Marco 3 (Provisório)

## Identificação

- **Equipe:** Luiz Matheus Silva Carvalho — 515145; Wanderson Soares da Silva — 538348
- **Marco e data:** Marco 3 — 27/11/2026
- **Trilha:** A — API pública de dados abertos sobre municípios do Ceará
- **Área temática:** Tecnologia e Produção
- **Endereço público do produto:** https://api-municipios-ceara.onrender.com
- **Documentação interativa:** https://api-municipios-ceara.onrender.com/docs
- **Repositório:** https://github.com/luizmatheusdp/Projeto-Interfaces-de-Programa-o
- **Commit ou tag desta entrega:** `PREENCHER COM O COMMIT FINAL`

O projeto consiste em uma API pública que permite consultar informações sobre municípios do Ceará utilizando os códigos oficiais do IBGE. A solução foi desenvolvida para facilitar o acesso e o reúso de dados públicos por pessoas externas à universidade.

## Campo 1 — O que funciona hoje

1. Acessar a API publicamente pelo endereço https://api-municipios-ceara.onrender.com.
2. Consultar a documentação interativa da API pelo endereço https://api-municipios-ceara.onrender.com/docs.
3. Consultar informações de municípios do Ceará por meio da rota `GET /municipios/{codigo}`.
4. Informar o código IBGE de Fortaleza (`2304400`) e receber uma resposta JSON com:
   - Código do município;
   - Nome;
   - Microrregião;
   - Mesorregião;
   - Região imediata;
   - Região intermediária;
   - Sigla e nome do estado;
   - Região brasileira.
5. Validar códigos IBGE, aceitando somente códigos com sete dígitos numéricos.
6. Rejeitar códigos inválidos e municípios que não pertencem ao Ceará.
7. Tratar falhas de comunicação com o serviço do IBGE, retornando os códigos HTTP adequados.
8. Executar os testes automatizados utilizando `python -m pytest -v`, obtendo três testes aprovados.

A API utiliza os dados disponibilizados pelo serviço de Localidades do IBGE e não exige instalação para ser utilizada publicamente.

## Campo 2 — O que mudou desde o marco anterior

- **Passou a existir:**
  - API publicada e acessível pela internet;
  - Documentação interativa disponível por meio do Swagger;
  - README atualizado com instruções de utilização, exemplos de requisições e explicação dos campos retornados;
  - Documentação das fontes de dados e dos termos de utilização do IBGE;
  - Testes automatizados para consulta válida, código inválido e município fora do Ceará;
  - Registro dos testes realizados no arquivo `evidencias/testes-pytest.txt`;
  - Registro de requisições válidas e inválidas na pasta `evidencias/`;
  - Contato com três pessoas externas à UFC;
  - Registro dos três retornos recebidos no arquivo `evidencias/convite-externo.md`;
  - Atualização do diário de bordo com as atividades de desenvolvimento, publicação e avaliação externa;
  - Organização da estrutura do repositório, incluindo documentação, código, testes e evidências.

- **Foi cortado, e por quê:**
  - A inclusão de informações populacionais e socioeconômicas não foi implementada, pois exigiria novas fontes de dados e aumentaria o escopo do projeto;
  - A inclusão de informações climáticas também não foi realizada, apesar da sugestão de um usuário externo, pois exigiria integração com outro serviço;
  - A busca de municípios por nome e a listagem completa dos municípios não foram implementadas, mantendo o foco na consulta individual por código IBGE.

Essas funcionalidades foram mantidas como possibilidades de evolução futura.

## Campo 3 — Alcance

Os resultados são baseados nos registros disponíveis em `evidencias/evidencias.csv` e `evidencias/convite-externo.md`.

| Indicador | Planejado | Obtido |
| :-- | :-- | :-- |
| Alcançabilidade | 3 pessoas externas à UFC utilizando a API | 3 pessoas convidadas e 3 testes registrados |
| Retorno qualitativo | 3 retornos de usuários externos | 3 retornos recebidos |
| Resultado do produto | 1 rota funcional, documentada e publicada | 1 rota funcional e publicada |
| Formação acadêmica | Registros semanais no diário de bordo | Registros de atividades e dificuldades documentados |

### Feedback dos usuários externos

- **Usuário 1 — Comerciante:** relatou que achou complexo entender como a API funciona.
- **Usuário 2 — Auxiliar de depósito:** conseguiu acessar a API sem dificuldades e sugeriu a inclusão de informações climáticas do município.
- **Usuário 3 — Comerciante:** considerou a API funcional e bem desenvolvida, mas apontou a necessidade de uma documentação mais completa, explicando os endpoints e parâmetros.

### Análise dos resultados

Os testes realizados demonstraram que a API consegue consultar informações municipais e disponibilizá-las em formato JSON.

O contato com pessoas externas permitiu identificar que, apesar do funcionamento técnico, a facilidade de utilização e a documentação são aspectos importantes para melhorar o acesso ao produto.

A equipe também identificou que sugestões de usuários podem indicar possibilidades de evolução, mas precisam ser avaliadas considerando o tempo disponível e o escopo da ação.

## Campo 4 — Obstáculos e replanejamento

Durante a execução da ação, foram identificadas algumas dificuldades:

- A API do IBGE retorna lista vazia para determinados códigos inexistentes, exigindo tratamento específico para evitar erros inesperados;
- Ocorreram falhas temporárias de comunicação com o serviço do IBGE, sendo necessário implementar tratamento de timeout;
- A disponibilização da API exigiu configuração de hospedagem em uma plataforma externa;
- Inicialmente, o endereço utilizado nos convites era local (`127.0.0.1`), impossibilitando o acesso de pessoas externas;
- Os testes externos demonstraram que nem todos os usuários compreendem facilmente como utilizar uma API;
- A sugestão de inclusão de informações climáticas exigiria uma nova integração e ampliação do escopo.

### Replanejamento

Com base nas dificuldades e nos retornos recebidos, a equipe realizou ou planejou as seguintes melhorias:

- Disponibilizar a API publicamente por meio do Render;
- Melhorar o README com exemplos práticos de utilização;
- Explicar os parâmetros da rota e os campos retornados;
- Manter os testes automatizados para verificar o funcionamento;
- Organizar os registros de utilização e os retornos dos usuários;
- Documentar as limitações da solução;
- Manter sugestões de novas funcionalidades como possibilidades para versões futuras.

A equipe priorizou a conclusão de uma API funcional, publicada e documentada, em vez de adicionar funcionalidades que poderiam comprometer a entrega.

## Campo 5 — Autopontuação

Marque `n.a.` somente nas dimensões que não puderem ser avaliadas. A nota é calculada por:

`Nota = 10 × pontos obtidos / pontos aplicáveis`

| Dimensão | n.a.? | Pts (0–2) | Por quê, em uma linha |
| :-- | :-- | :-- | :-- |
| D1 Qualidade técnica | | 2 | API publicada, com consulta de municípios, validações, tratamento de erros e testes automatizados. |
| D2 Alcance e adequação ao público | | 2 | Três pessoas externas à UFC utilizaram a API e forneceram retornos sobre sua experiência. |
| D3 Documentação e reprodutibilidade | | 2 | README, Swagger, instruções de instalação, exemplos de requisições e documentação das fontes disponíveis. |
| D4 Registro do processo | | 2 | Diário de bordo, histórico do repositório, testes e registros dos contatos externos organizados. |
| D5 Autoavaliação e reflexão | | 2 | A equipe identificou dificuldades, analisou os retornos recebidos e registrou possibilidades de melhoria. |

## Antes de entregar

- [x] A API possui endereço público.
- [x] A rota principal está implementada.
- [x] Os testes automatizados foram executados e aprovados.
- [x] Existem registros de requisições válidas e inválidas.
- [x] Três pessoas externas foram convidadas e forneceram retorno.
- [x] Os feedbacks estão registrados.
- [x] O README contém instruções e exemplos de utilização.
- [x] A fonte de dados e os termos de uso estão documentados.
- [ ] O diário de bordo está consolidado e atualizado até o Marco 3.
- [ ] O commit final foi identificado e publicado.
- [ ] Todas as evidências finais estão organizadas no repositório.
- [ ] A equipe realizou a revisão final do produto e da documentação.

---

**Projeto desenvolvido como ação de extensão da disciplina CC0464 — Interfaces de Programação de Aplicação, da Universidade Federal do Ceará (UFC), semestre 2026.2.**
