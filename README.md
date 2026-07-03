# Instituto Odílio Garcia

Site institucional para o Instituto Odílio Garcia (IOG), organização sem fins lucrativos dedicada à preservação da memória e promoção de estudos sobre a vida e o ato heroico de Odílio Garcia.

## Objetivo

Preservar a memória de Odílio Garcia, herói itajaiense que salvou vidas em um incêndio em 1965, e promover pesquisa histórica, educação cívica e difusão cultural.

## Funcionalidades

- Página inicial com apresentação da missão do instituto
- Seção "O que é o IOG" com história e atividades da organização
- Seção "Quem foi Odílio Garcia" com biografia do homenageado
- Seção de artigos com link para publicação acadêmica externa
- Seção de registros com acervo fotográfico e chamada para doações
- Design responsivo (CSS Grid) com menu fixo e navegação por âncoras
- Acessibilidade com atributos ARIA e roles semânticos

## Tecnologias

- HTML5 (semântico com ARIA)
- CSS3 (Grid, Flexbox, variáveis, media queries)
- Google Fonts (Merriweather, Inter)

## Arquitetura

Site estático de página única com navegação interna por âncoras.

```
Instituto-Odilio-Garcia/
├── index.html                      # Página principal
├── style.css                       # Estilos
├── instituto-odilio-garcia.jpg     # Logo/retrato
├── odilio-garcia.jpg               # Retrato estilizado
└── README.md
```

> **Nota:** O arquivo `script.js` é referenciado no HTML para inserir o ano atual no rodapé, mas não está presente no repositório. O rodapé exibirá o texto "©  Instituto Odílio Garcia" sem o ano até que o script seja adicionado.

## Execução

Abra o arquivo `index.html` em qualquer navegador moderno.

```bash
# Ou sirva localmente
python -m http.server 8000
```

## Conhecimentos demonstrados

- Desenvolvimento web com HTML semântico e acessível
- CSS moderno com Grid, variáveis e design responsivo
- Design institucional com tipografia e paleta de cores profissionais
- Estrutura de conteúdo para organização sem fins lucrativos
- Navegação por âncoras com menu sticky

## Melhorias futuras

- Adicionar o arquivo `script.js` com funcionalidades dinâmicas
- Implementar galeria de imagens do acervo
- Adicionar formulário de contato funcional
- Incluir página de linha do tempo histórica
- Integrar com redes sociais
- Suporte a múltiplos idiomas

## Licença

MIT
