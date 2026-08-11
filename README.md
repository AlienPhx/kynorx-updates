# KYNORX — Updates

Este repositório é público e contém **apenas artefatos de atualização**
(o arquivo `latest.json` e, como *Releases*, os pacotes `.zip` de cada
versão) — nunca código-fonte. O código-fonte do KYNORX vive em um
repositório privado separado.

O sistema instalado consulta `latest.json` (via
`raw.githubusercontent.com`, sem autenticação) para saber se há uma
versão mais nova e, se houver, baixa o `.zip` correspondente listado
em `download_url`.

Para publicar uma nova versão, veja `instalador/COMO-GERAR.md` no
repositório do sistema (seção "Publicando uma atualização").
