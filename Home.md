Welcome to the cartorios wiki!

Lembretes:

* Conferir os *rótulos de especialidade* "padronizados" (consagrados pelo uso), por exemplo em https://www.cartoriosp.com.br e similares.

*  Usar http://create.frictionlessdata.io/  para criar o datapackage.json

* Listar especialidades deduzada dos titulos e depois criar planilha de termos consistente

* Gerar nomes dos cartórios em formato URN-LEX e estabelecer convenção para denominação por especialidade, ou seja, todas as especialidades são sinônimos do cartório. Por exemplo: "5º Oficial de Registro de Títulos e Documentos Civil de Pessoa Física da Capital - SP" é o `br;sp;sao.paulo:cartorio;5.oficial;rtd;pf`  

----

Conforme [COMUNICADO CG Nº 726/2018](https://www.extrajudicial.tjsp.jus.br/pexPtl/visualizarDetalhesComunicado.do?nuAnocomunicado=2018&nuSeqcomunicado=698), fica subintendido que cartórios são "UNIDADES DO SERVIÇO EXTRAJUDICIAL DO ESTADO" e recebem do mesmo a "ATRIBUIÇÃO PARA A LAVRATURA DE ESCRITURA PÚBLICA", etc.  sendo "VEDADA A PRÁTICA DE QUALQUER ATO DO OFÍCIO FORA DO TERRITÓRIO DO MUNICÍPIO PARA O QUAL FOI OUTORGADA A DELEGAÇÃO". Portanto há uma clara delimitação da jurisdição do cartório.  

----

## Outros problemas com o site

O domínio `mj.gov.br` redireciona para `justica.gov.br`, o que sugere que realmente anda meio abandonado.

Ao tentar o procedimento mais simples, `wget -c   http://portal.mj.gov.br/CartorioInterConsulta/consulta.do?action=baixarCSVTodosCartorios`, nos deparamos com o seguinte aviso:

```
https://portal.mj.gov.br/CartorioInterConsulta/consulta.do?action=baixarCSVTodosCartorios
Resolvendo portal.mj.gov.br (portal.mj.gov.br)... 189.9.0.119
Conectando-se a portal.mj.gov.br (portal.mj.gov.br)|189.9.0.119|:443... conectado.
ERRO: não foi possível verificar o certificado de portal.mj.gov.br, emitido por “CN=GlobalSign Organization Validation CA - SHA256 - G2,O=GlobalSign nv-sa,C=BE”:
  Não foi possível verificar localmente a autoridade do emissor.
Para se conectar a portal.mj.gov.br de forma insegura, use "--no-check-certificate".
```
