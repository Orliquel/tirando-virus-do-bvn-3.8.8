# Tirando vírus do BvN 3.8.8

Investigação comunitária de segurança do **Bleach vs. Naruto 3.8.8** e registro dos testes de uma montagem local em português brasileiro.

## Situação em 15/12/2026

**Single Play → Single vs People funcionou até o início da luta** em uma montagem local no Windows Sandbox com a rede desligada. A seleção dos dois jogadores abriu após a correção do erro 1024. Ainda falta validar outros modos e o controle físico.

[Leia o relatório com os achados, as correções e o roteiro de teste](docs/estado-atual.md).

| Versão | Resultado |
| --- | --- |
| Executável original | O Defender registrou detecções e 46 de 69 mecanismos do VirusTotal sinalizaram o arquivo. Trate-o como malicioso. |
| ZIP offline de 14/12 | 6 de 61 mecanismos sinalizaram o pacote. A causa continua em investigação. |
| Montagem jogável de 15/12 | Teste funcional em ambiente isolado. Os laudos anteriores não cobrem esta versão. |

## Por que havia código de rede?

A base contém salas de rede local com senha. Também encontramos código para consultar o identificador do computador, enviar registros de partidas e verificar uma lista remota. A análise não confirmou transmissão bem-sucedida. A montagem local removeu os fluxos identificados e as opções de atualização.

Este repositório publica documentação. Mantemos fora dele os binários, arquivos extraídos, credenciais, relatórios brutos e caminhos pessoais.

Documentação organizada pelo Codex com acompanhamento de Orliquel. As conclusões são provisórias.

## Evidências e próximos passos

- [Estado atual e evidências](docs/estado-atual.md)
- [Como contribuir com segurança](CONTRIBUTING.md)
- [Registro do executável original no VirusTotal](https://www.virustotal.com/gui/file/4281AA82E909EE9825436397897371788A10955AE53A0449140017B22CF8FE93/behavior)

Ajuda com fontes confiáveis, interpretação de indicadores e revisão da documentação é bem-vinda por Issues e Pull Requests. Não envie executáveis, arquivos compactados suspeitos, dumps ou dados pessoais.
