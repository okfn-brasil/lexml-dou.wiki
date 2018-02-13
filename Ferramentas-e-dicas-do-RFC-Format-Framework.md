A proposta da IETF não é muito diferente, possuem um original ruim  (análogo ao TXT de leis) e precisam criar um formato interno de referência para então converter para as diversas variantes. 

A sugestão é aproveitar as ferramentas já construídas como o id2xml e adaptar para as nossas leis, voltando às origens com a tese Dorante (1997) e [Oliveira et. al 2016](https://www.alice.cnptia.embrapa.br/bitstream/doc/1059658/1/APestruturahipertextosOliveiraetal.pdf)... E o próprio formato XML do LexML adaptado ao XML das RFCs. Pode-se fixar o parser para um passo-a-passo antes da conversão completa, tendo o XML simples como formato intermediário.

PS: o mesmo vale para a conversão de WHOIS, para qual já existem alguns softwares não-padronizados: whois2xml seria o primeiro passo antes da análise semântica. 

## Referências
ver https://github.com/rfc-format/draft-iab-rfc-css-bis/issues/27

* [RFC 7992](https://tools.ietf.org/rfc/rfc7992.txt), "HTML Format for RFCs". [good html](https://www.greenbytes.de/tech/webdav/rfc7990.html).

* https://tools.ietf.org/html/rfc2629

* Conversor do XML em HTML, (instalar com pip e usar defaults) `xml2rfc RFCfile.xml --html` https://pypi.python.org/pypi/xml2rfc

* Conversor de TXT em XML. Instalar com  https://pypi.python.org/pypi/id2xml/1.4.0  usar conforme `id2xml --help`

-----

## DICAS
...

### Dica1

Adotar código de cores nos labels,

![](https://cloud.githubusercontent.com/assets/557395/17673693/f6391676-632a-11e6-9971-945623b68e16.png)

ver detalhes em https://github.com/frictionlessdata/implementations/blob/master/README.md#labels