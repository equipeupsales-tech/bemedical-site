# Site da Be Medical

Site institucional da Be Medical — tecnologia de imagem para dermatologia.
Endereço: **bemedical.com.br**

## Como trocar um texto

1. Clique em **`index.html`** na lista de arquivos acima
2. Clique no **ícone de lápis** (canto superior direito)
3. Ache a frase que quer mudar — os blocos estão marcados com comentários:
   `TOPO`, `ABERTURA`, `VER, COMPARAR, ACOMPANHAR`, `TECNOLOGIA QUE TRABALHA COM O MÉDICO`,
   `NOSSAS SOLUÇÕES`, `CONTATO E RODAPÉ`
4. Altere **apenas o texto entre `>` e `<`**
5. Clique em **Commit changes**

Em cerca de um minuto o site no ar já mostra a alteração.

> Deu errado? Nada se perde. Toda versão fica guardada na aba **Commits** — dá para voltar
> para qualquer uma delas.

## Para onde vão os botões

Todos os botões "Falar com a nossa equipe", os blocos do bederm e do behair e a faixa dos dermatoscópios abrem o WhatsApp
pelo link `wa.link/7tcu0w`. Para trocar o número de destino, altere o link no painel do
próprio wa.link — não precisa mexer no site.

Quando existir a página de um produto, troque o `href` do bloco dele em `NOSSAS SOLUÇÕES`.

## O que é cada arquivo

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | A página inteira: todos os textos e a estrutura |
| `assets/style.css` | Todo o visual: cores, tamanhos, espaçamentos |
| `assets/logo-bemedical-preto.svg` e `-branco.svg` | Logo do topo e do bloco final |
| `assets/lente-bederm.svg` e `lente-behair.svg` | As lentes do bederm e do behair |
| `assets/dermatoscopio-be300.webp`, `-be400.webp`, `-be500.webp` | Os três dermatoscópios do quadro preto |
| `assets/favicon.svg` e `apple-touch-icon.png` | Ícone da aba do navegador e do celular |
| `assets/og-be-medical.png` | Imagem que aparece quando o link é compartilhado |
| `robots.txt` e `sitemap.xml` | Dizem ao Google que o site pode ser lido e qual é a página. Ao criar páginas novas, incluí-las no `sitemap.xml` |
| `CNAME` | Diz ao GitHub qual é o domínio. **Não apagar** |

Os logos e as lentes são cópias da pasta oficial da marca (`marca/`). Se a marca mudar,
copie de lá de novo — nunca redesenhe aqui.

O símbolo da abertura (lente + "be") está desenhado dentro do próprio `index.html`, a partir
do arquivo oficial, para poder ter a animação de entrar em foco.

## Como trocar a foto de um dermatoscópio

Suba a imagem nova em `assets/` com **o mesmo nome** da antiga (`dermatoscopio-be300.webp`,
por exemplo). Ela precisa ter fundo transparente, ser quadrada e mostrar o aparelho de
frente, ocupando a imagem inteira. O tamanho de cada um na página segue a proporção real
entre os aparelhos e é definido no `style.css`.

## Regras de texto que valem para o site

- **be medical**, **bederm**, **behair** e **see beyond** sempre em minúsculas.
- O sistema nunca "diagnostica" nem "detecta": a decisão é sempre do médico.
- Sem promessa de resultado clínico e sem citar IA como função pronta.

## Detalhe técnico

Ao alterar `style.css`, incremente o número em `?v=` dentro do `index.html`.
Isso obriga o navegador de quem já visitou a baixar a versão nova em vez de usar a antiga.
