# Estado da análise

Atualizado em 15/12/2026

**Single Play → Single vs People chegou à luta na montagem local PT-BR.** O teste ocorreu no Windows Sandbox com rede desativada. O isolamento impede concluir se o jogo tentaria acessar a internet em outro ambiente. A segurança da montagem continua em avaliação.

## Como distinguir as versões

| Amostra | Evidência | Limite |
| --- | --- | --- |
| Executável original | 46/69 no VirusTotal e alertas do Defender | Tratar como malicioso. Histórico e hash abaixo. |
| ZIP offline PT-BR de 14/12 | 6/61 no VirusTotal | Anterior à remoção estrutural. |
| Montagem jogável de 15/12 | Seleção de dois jogadores e início da luta observados | Sem laudo próprio do VirusTotal. |
| Revisão posterior de 15/12 | Montagem e verificações internas concluídas sem iniciar o jogo | Falta repetir o teste de partida após remover os links do título. |

## Rede e privacidade

A análise estática encontrou três funções distintas na base de código. Não sabemos por que os autores as incluíram nem quais versões as expuseram ao público.

- **Rede local.** `LANServerCtrl` abre uma escuta e o código inclui cliente, descoberta de salas e campos de senha. As mensagens de senha incorreta aparecem em `HostDetailDialog`. Não encontramos evidência de que essas senhas bloqueiem pastas do Windows.
- **Identificação e partidas.** `GameInputer.initInput` chama `SocketMsgFactory.createHostMsg`, que prepara uma consulta ao UUID do computador. A chamada ocorre durante a inicialização dos controles. `RecordVO.saveRecord` chama `uploadRecord(10)`. O fluxo prepara registros de partidas e identificador para envio HTTP, com opção habilitada por padrão no código. Não confirmamos transmissão bem-sucedida.
- **Atualizações.** `UpdateUtils` consulta dados de versão e uma lista remota chamada `darksouls.txt`. O código prevê encerrar o aplicativo se encontrar o identificador na lista. Não encontramos nesse fluxo instalação automática de executáveis ou bloqueio de arquivos pessoais.

O inventário do SWF de compatibilidade de entrada mostrou um bloco de código e nenhuma tag `DefineBinaryData`. A tabela de origem tem 1.960 entradas. A criptografia dos recursos de personagens é local. A análise não exclui dados codificados ou chamadas dinâmicas.

## O que mudou na montagem local

O carregador local substituiu o executável original e o painel de diagnóstico. A gravação quadro a quadro mostrou que as mensagens `activate`, `heartbeat` e `load` vinham do campo de texto de `Probe.as`. Essa observação explica a janela gravada. A consulta de UUID encontrada no código original é uma questão separada.

A montagem remove registros de classes e corpos de métodos ligados a LAN, UUID, envio de partidas e atualizações. Também retira as opções de atualização manual e automática. Permanecem índices, metadados e preferências antigas por compatibilidade. O JoyBridge original foi preservado fora da montagem e continua sem ser iniciado. O jogo lê controles por uma via separada. Controle físico e vibração ainda precisam de teste.

## Falhas e regressão

| Sintoma | Alteração | Resultado observado |
| --- | --- | --- |
| Tela vazia com erros 1065 e 1069 | Corrigir referências ao inicializador e às entradas de rede removidas | O carregamento avançou. |
| Título com N/A e parada em Imagens 5/5 | Usar só o catálogo PT-BR no caminho de fallback. Dois carregamentos de idioma podiam chamar a inicialização duas vezes. | O menu abriu com texto em português. |
| Erro 1024 em `SelectFighterStage.addFighterItem` antes da seleção | Preservar índices AVM2 ao retirar métodos, evitando a compactação global | A seleção abriu e a luta começou. |

Para repetir o teste, iniciar uma única cópia em Sandbox sem rede, abrir **Single Play → Single vs People**, selecionar os dois lados e verificar a entrada na arena. Registrar a revisão, o hash e qualquer erro. Ainda faltam testes de fim de partida, reabertura, outros modos e controle físico. Fechar a Sandbox descarta os dados locais da sessão.

## VirusTotal em 14/12/2026

Os links identificam cada amostra pelo SHA-256. Os placares são históricos.

- [ZIP PT-BR, 6/61](https://www.virustotal.com/gui/file/aad2063ef091a08724f710c38d0d2821c1a52576500a3b10866de87f6dfd4755/detection). A tabela de relações exibia 173 entradas, das quais 68 tinham placar.
- [BvN.Offline.exe, 9/69](https://www.virustotal.com/gui/file/8329f83bfe4e6694dc94b18caa9dc9285d3b9f61f9fc825e52098a680396ec62/detection). Avira, Elastic e WithSecure repetiram os rótulos do ZIP. SentinelOne distinguiu arquivo compactado de executável.
- [full-corrected.swf, 2/61](https://www.virustotal.com/gui/file/5e240d78a62cb34057af3f1f93288ae395f7111777bbbb9d449a536151045c9c/detection). TrendMicro e HouseCall indicaram `HEUR_SWFHS.E`.

A coincidência de rótulos não estabelece a causa dos alertas. Não classificamos as detecções como falsos positivos.

## Histórico do executável original

Registro de 29/09/2026. O objetivo era identificar componentes suspeitos e registrar o que as evidências permitem afirmar. Nenhum arquivo do jogo deve ser executado no Windows normal.

### Amostra principal

| Campo | Valor observado |
| --- | --- |
| Nome reportado | `Bleach vs. Naruto.exe` |
| SHA-256 | `4281AA82E909EE9825436397897371788A10955AE53A0449140017B22CF8FE93` |
| Tamanho | 3.232.256 bytes (aprox. 3,08 MiB) |
| Arquitetura | PE 32-bit |

### Evidências observadas

### Microsoft Defender

- `Trojan:Win32/Conteban.A!ml` foi registrado para cópias do executável e colocado em quarentena.
- `Trojan:Win32/Wacatac.H!ml` foi registrado em uma cópia de análise em 28/09/2026 e colocada em quarentena. O evento consultado não permite afirmar, sozinho, se aquela instância chegou a executar.
- Arquivos compactados antigos também tiveram detecções (`Trojan:Win32/Suschil!rfn` e `Ravartar!rfn`). Os hashes e o membro exato responsável por cada alerta não estão disponíveis nesta documentação.

### VirusTotal

A página vinculada registra **46/69 mecanismos** sinalizando o executável. Essa proporção não deve ser interpretada como chance de infecção. O relatório de comportamento mostra os rótulos `enigma`, `obfuscated` e `detect-debug-environment`, além de classificações comportamentais relacionadas a descoberta de processos/sistema, evasão de sandbox e injeção de processo. Rótulos de comportamento são evidências para investigar, não uma confirmação de que cada técnica ocorreu com sucesso.

O relatório também mostra um processo filho em `%TEMP%` chamado `D40BVNU30DKUP3BW.exe`. Ele pode ser um stub desempacotado ou outro componente; ainda não há artefato bruto que confirme sua função. As resoluções DNS visíveis incluem `a1672.dscr.akamai.net` e `eip-terr-na.cdp1.digicert.com.akahost.net`; os dados disponíveis não identificam um servidor de comando e controle.

### Análise estática local

- O relatório PE registra 6 de 8 seções com entropia alta e apenas 8 imports visíveis, incluindo `LoadLibraryA`, `GetProcAddress` e `ShellExecuteA`. Isso é compatível com empacotamento e limita o que a tabela de imports revela.
- Os relatórios locais atribuem o empacotamento a Enigma Protector, mas `die-scan.txt` está vazio. A identificação do packer precisa ser repetida e preservada com a saída original da ferramenta.
- O relatório de depuração menciona detecção de depurador e o rótulo `USBLEN26`, mas não há trace bruto de execução anexado. Esses itens permanecem alegações do relatório, não comportamento reproduzido.

### Evidência reportada, ainda não confirmada

Hermes relatou propagação por USB. O ambiente, a mídia envolvida e os artefatos originais dessa observação não foram localizados; portanto, não há confirmação de cópia para um pendrive real.

### Execução dinâmica

Foi preparada uma configuração do Windows Sandbox com rede e clipboard desativados, executável montado em leitura e uma pasta isolada para saída. Em 29/09/2026, o usuário informou ter iniciado `TermService` e a configuração offline foi aberta novamente. **Até a última checagem, nenhum relatório havia sido coletado e a execução dentro do convidado não estava confirmada.** Não desative o Defender nem conecte mídia USB para tentar reproduzir a alegação.

Mesmo quando houver resultado, uma execução sem rede não prova ausência de comportamento condicionado à conectividade. Não tratar silêncio, travamento ou falta de detecção como evidência de limpeza.

### Conclusão provisória

O executável deve ser tratado como malicioso e mantido fora do Windows normal. As detecções conflitantes (`Conteban`, `Wacatac` e os rótulos do VirusTotal) não bastam para nomear com segurança uma única família nem para afirmar quais arquivos da extração são payloads. A próxima evidência útil é um relatório dinâmico bruto, correlacionado por hash, com árvore de processos, arquivos criados, alterações de registro e tentativas de rede dentro do Sandbox.
