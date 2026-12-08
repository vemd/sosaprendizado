# SosAprendizado · apresentação

Landing page pública da SosAprendizado em Angola. A idade mínima é 14 anos. Os cursos destinam-se a alunos a partir da 10.ª classe. Dos 14 aos 17 anos, um adulto responsável cria e gere a conta. O código da aplicação e as credenciais ficam fora deste repositório.

O GitHub Pages publica esta página a partir da raiz do ramo `main`. O domínio canónico é `sosaprendizado.com`, definido no ficheiro `CNAME`.

A demonstração de Matemática funciona apenas no navegador e não envia respostas nem cria um perfil. A página não instala ferramentas de publicidade ou análise.

Os Termos de utilização e a Política de privacidade são os mesmos na app e no site. O comando `node app/scripts/build-landing-legal.mjs`, executado na raiz do projeto, gera essas páginas, a ajuda e o sitemap a partir de `app/src/lib/legal.ts`.
