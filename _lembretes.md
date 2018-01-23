Lembretes:

Acrescentar portaria, por exemplo [esta aqui ou mais simples](http://portal.imprensanacional.gov.br/web/guest/consulta?p_p_id=101&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_101_struts_action=%2Fasset_publisher%2Fview_content&_101_returnToFullPageURL=http%3A%2F%2Fportal.imprensanacional.gov.br%2Fweb%2Fguest%2Fconsulta%3Fp_auth%3DViRmrDrj%26p_p_id%3D3%26p_p_lifecycle%3D1%26p_p_state%3Dnormal%26p_p_state_rcv%3D1&_101_assetEntryId=1067446&_101_type=content&_101_groupId=68942&_101_urlTitle=portaria-dirap-n-6-423-4pc2-de-14-de-dezembro-de-2017&_101_redirect=http%3A%2F%2Fportal.imprensanacional.gov.br%2Fweb%2Fguest%2Fconsulta%3Fp_p_id%3D3%26p_p_lifecycle%3D0%26p_p_state%3Dmaximized%26p_p_mode%3Dview%26_3_modifiedselection%3D1%26_3_keywords%3Dlei%26_3_modifieddayFrom%3D15%26_3_modifiedfrom%3D15%252F12%252F2017%26_3_modified%3D%255B20171215000000%2BTO%2B20171215235959%255D%26_3_groupId%3D0%26_3_modifiedto%3D15%252F12%252F2017%26_3_modifieddayTo%3D15%26_3_ddm_21040_pubName_pt_BR_sortable%3D%26_3_modifiedyearTo%3D2017%26_3_modifiedyearFrom%3D2017%26_3_modifiedmonthFrom%3D11%26_3_cur%3D1%26_3_struts_action%3D%252Fsearch%252Fsearch%26_3_modifiedmonthTo%3D11&inheritRedirect=true), não usa articulação e permite tabelas... Termina em assinatura.

Grupo de trabalho na Europa: http://eur-lex.europa.eu/eli-register/about.html

Priorizar [[Ferramentas e dicas do RFC Format Framework]]

## Links

* http://linter.structured-data.org/examples/

Ferramentas para apoiar a redação com marcação semântica
* https://www.schemaapp.com/
* http://www.dbpedia-spotlight.org/

Ferramentas para conferir fragmentos ou páginas inteiras:
1. https://search.google.com/structured-data/testing-tool
2. https://www.bing.com/toolbox/markup-validator
3. http://linter.structured-data.org/

Tutorial básico: http://schema.org/docs/gs.html 
ou mais completo em https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/itemscope

## 2018, sugestões de Caso de Uso
...

Textos normativos longos e com anexos:
* (gerado em XHTML) [urn:lex:br:ministerio.fazenda;secretaria.receita.federal.brasil:instrucao.normativa:2016-05-06;1634](http://lexml.gov.br/urn/urn:lex:br:ministerio.fazenda;secretaria.receita.federal.brasil:instrucao.normativa:2016-05-06;1634)  (ver [transcrição do PDF](http://sijut2.receita.fazenda.gov.br/sijut2consulta/link.action?&visao=original&idAto=73658))
* ...

## Blockchain

* Foi lançada a v1.0 do [Hyperledger](https://en.wikipedia.org/wiki/Hyperledger) em 2017, testar https://hyperledger-fabric.readthedocs.io/en/latest/index.html

* Mini-blockchains para apresentação didática:
   - [Let’s Build the Tiniest Blockchain, In Less Than 50 Lines of Python](https://medium.com/crypto-currently/lets-build-the-tiniest-blockchain-e70965a248b)... e seus semelhantes em Javascript: 
   - https://gist.github.com/thinkholic/35f3b4bdcd107d0bc088b6681e39e414 (js-translation of https://gist.github.com/aunyks/8f2c2fd51cc17f342737917e1c2582e2) 
   -  https://www.savjee.be/2017/07/Writing-tiny-blockchain-in-JavaScript/

* entrelaçamentos com git: pode-se manter o uso do git para dados e do blockchain para o livro de endoços. https://stackoverflow.com/questions/46192377/why-is-git-not-considered-a-block-chain  ... e proposta em construção, https://github.com/gitchain/gitchain

### Blockchain em DOI e CNPJ

Ver proposta em https://www.slideshare.net/sopekmir/blockchain-for-digital-identifiers
que tomou como casos de uso o [LEI](https://en.wikipedia.org/wiki/Legal_Entity_Identifier) (identificador de organizações que tomam parte em transações que demanda resolução como o ISSN [exemplos são fake](http://lei.info/5493001KJTIIGC8Y1R12)) e o [DOI](https://en.wikipedia.org/wiki/Digital_object_identifier)... Conferência http://eurofiling.info/portal/tode2016/
* Usou plataforma Ethereum e consenso por consórcio (3 organizações curadoras no exemplo).
* ..
Ver também [complemento de segunda apresentação do mesmo autor](https://www.slideshare.net/sopekmir/how-can-blockchain-amplify-digital-identifiers-improving-data-persistence-openness-and-trust-in-the-modern-world-68539778?next_slideshow=1)... Parte interessante: "Embedding Ontology into the Blockchain - Since Blockchain is a state machine - Ontology can not be an external object to the Blockchain .", inventaram um método para traduzir o RDF em Solidity. 

Sugere: 
* https://namecoin.org
* https://blockstack.org
* ... outros que lidam com a resolução de nomes.
* sugere que os sistemas de ID (e resolução de URNs) são pre-requisito para aplicações descentralizadas. 
* reforça o uso de consórcios

Outros links:
* https://en.wikipedia.org/wiki/Zooko%27s_triangle
* https://www.xbrl.org
* uso do [IPNS (names) no  IPFS](https://medium.com/@yaniv_g/hosting-websites-on-ipfs-with-ipns-b94659c42b52)


