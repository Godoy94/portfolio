# Portfólio de Gustavo Godoy

Site pessoal de Gustavo Godoy (GitHub [Godoy94](https://github.com/Godoy94)), desenvolvedor front-end em São Paulo. A página apresenta uma introdução curta e oito repositórios públicos, com demonstração quando ela já existe.

O texto está em português (pt-BR). Não há histórico de emprego, anos de experiência, certificações nem dados de contato além do GitHub: o que só o Gustavo sabe está marcado como **TODO**.

## Stack

HTML, CSS e JavaScript, sem framework e sem etapa de build. A fonte Montserrat vem do Google Fonts. O restante (estilos, foto, logotipos e favicon) fica no repositório.

## Como rodar

Na raiz do projeto:

```bash
python3 -m http.server 4173
```

Abra [http://localhost:4173](http://localhost:4173).

Também funciona abrir `index.html` direto no navegador, porque CSS, script e imagens usam caminhos relativos.

## Deploy na Vercel

O site é estático e a `index.html` está na raiz. Não precisa de `vercel.json` nem de comando de build.

1. Importe o repositório `Godoy94/portfolio` na Vercel.
2. Framework Preset: **Other**.
3. Deixe Build Command vazio e Output Directory na raiz (`.` ou o padrão da Vercel para site estático).
4. Faça o deploy.

## Link no ar

Este portfólio ainda não tem URL pública. Os projetos com demonstração são outros repositórios:

| Projeto | Demonstração | Código |
| --- | --- | --- |
| financialEducation | https://financial-education-two.vercel.app | https://github.com/Godoy94/financialEducation |
| changeColor | https://change-color-three.vercel.app | https://github.com/Godoy94/changeColor |
| login-html | https://login-html-eight.vercel.app | https://github.com/Godoy94/login-html |
| myDrums | https://my-drums.vercel.app | https://github.com/Godoy94/myDrums |
| whatsClone | https://whats-clone-one.vercel.app | https://github.com/Godoy94/whatsClone |
| appToDo | sem demonstração | https://github.com/Godoy94/appToDo |
| blog-films | sem demonstração | https://github.com/Godoy94/blog-films |
| housing-location-project | sem demonstração | https://github.com/Godoy94/housing-location-project |

## O que falta preencher

Antes de enviar o link a recrutadores, substitua estes TODOs em `index.html`:

- **LinkedIn:** o item de contato marcado `TODO: URL do LinkedIn`.
- **E-mail:** o item marcado `TODO: e-mail de contato` (use um link `mailto:`).
- **Currículo:** o item marcado `TODO: link do currículo em PDF`.
- **URL pública do portfólio:** o comentário no `<head>` pede `rel="canonical"`, `og:url` e `og:image` com a URL absoluta, depois do deploy.
- **Foto:** a imagem atual é `assets/me-img.png`, que já estava no repositório. Troque o arquivo se quiser outra foto e mantenha o texto alternativo.

Não invente cargo, empresa, datas ou certificados. Se quiser uma seção de experiência, escreva só o que for fato.
