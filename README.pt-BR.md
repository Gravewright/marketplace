# Marketplace do Gravewright

A assinatura e a publicação dos pacotes agora são feitas pelo workflow
**Sign and publish package**, com aprovação no ambiente `release-signing`.
Consulte [publicação, responsáveis e recuperação de chaves](PUBLISHING.pt-BR.md).

Catálogo assinado de módulos e sistemas. Novos ZIPs são publicados nas Releases
do Marketplace; os endereços das versões anteriores são preservados.

Configure no ambiente do VTT:

```dotenv
GRAVEWRIGHT_MARKETPLACE_URL=https://raw.githubusercontent.com/Gravewright/marketplace/main/gravewright.marketplace.json
GRAVEWRIGHT_MARKETPLACE_KEYS_FILE=/caminho/absoluto/marketplace/trusted-keys.json
```

Reinicie o VTT após alterar o ambiente. O arquivo de chaves contém somente chaves públicas Ed25519; a chave privada de publicação fica fora dos repositórios.

O catálogo usa uma lista JSON de registros assinados. O formato antigo com `schema_version`, `packages` e `revoked` não é aceito pelo host atual. Cada registro assina a identificação, versão, requisitos do SDK, URL HTTPS da release e SHA-256 do ZIP. Nome e descrição opcionais também são assinados. Veja [README.md](README.md) para o formato completo.

## Translator

Instale [Translator v0.2.0](https://github.com/Gravewright/marketplace/releases/tag/gravewright.translator-v0.2.0) e ative-o nos módulos de cada mesa. O idioma fica em **Configurações → Preferências**, dentro da mesa: inglês, português do Brasil e espanhol. A preferência é individual.

Esta versão exige um host com suporte a `manifest.locales`. A versão 0.2.0 contém 6.647 entradas por idioma, incluindo os textos preparados para o VTT 0.5.0, e documentação para outros módulos usarem a API oficial de tradução. Instalar traduções não atualiza o host. A cobertura e os limites estão documentados no [repositório Translator](https://github.com/Gravewright/translator).

## DnD 5e SRD

O [DnD 5e SRD 0.3.2](https://github.com/Gravewright/marketplace/releases/tag/gravewright.5e-srd-v0.3.2)
exige o **Gravewright VTT 0.5.0 ou mais recente** e reúne as regras de **2014 /
SRD 5.1** e **2024 / SRD 5.2.1** em um pacote: fichas de personagem, monstro e
item, criação guiada ou manual, ordem de turnos, moldes no mapa e monstros com botões
de ação. A mesa também pode montar personagens com os próprios itens, sem os compêndios.

Como proprietário do host, abra **Sistemas** e instale ou atualize o **DnD 5e
SRD**. Em uma mesa existente, selecione **0.3.2** em **Configurações →
Extensões** e recarregue as páginas abertas. O mestre escolhe a edição em
**Configurações → Sistema → Personalizar**.

Módulos de conteúdo precisam aceitar o sistema 0.3.2. O VTT 0.4.6 pode continuar
com a 0.3.0.

Os compêndios têm **2.536 entradas de itens**, **317 monstros do SRD 5.1** e
**330 do SRD 5.2.1**. São parciais e estão em inglês. A interface é em inglês; o
Translator acrescenta português e espanhol.

Veja nas [notas da versão](https://github.com/Gravewright/dnd-srd-5e/releases/tag/v0.3.2) e no
[repositório de origem](https://github.com/Gravewright/dnd-srd-5e) o que é automatizado e as licenças. A
release de origem tem o mesmo ZIP para instalação local.

## Savage Worlds Compatibility Package for Gravewright

O [Savage Worlds 0.2.1](https://github.com/Gravewright/marketplace/releases/tag/gravewright.savage-worlds-v0.2.1) exige o **Gravewright VTT 0.5.0 ou mais recente**. É um
sistema gratuito de SWADE com novas fichas de Carta Selvagem, de Extra e de treze
tipos de item, configuração da mesa no primeiro uso, Cartas de Ação inteiras na
ordem de turnos e automação de rolagens. Não inclui textos de livro, conteúdo de
jogo nem compêndios.

O dono do servidor abre **Sistemas** e instala ou atualiza o **Savage Worlds
Compatibility Package for Gravewright**. Em uma mesa existente, selecione a
**0.2.1** em **Configurações → Extensões** e recarregue as páginas abertas. O mestre
escolhe o baralho de ação e as regras da mesa quando a janela abre, e depois em
**Configurações → Sistema → Personalizar**.

Personagens, itens, baralhos e configurações salvos continuam com os dados deles. O
VTT 0.4.6 pode continuar com a 0.2.0. A interface é em inglês; o
Translator acrescenta português e espanhol.

Veja as [notas da versão](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright/releases/tag/v0.2.1) e o [repositório de origem](https://github.com/Gravewright/Savage-Worlds-Compatibility-Package-for-Gravewright) para
saber o que é automatizado, o aviso de permissão e as licenças. A publicação usa o
[fluxo assinado](PUBLISHING.pt-BR.md#publicar-savage-worlds-compatibility-package-for-gravewright).

## Gravewright 3D Dice

Instale [Gravewright 3D Dice v0.1.4](https://github.com/Gravewright/marketplace/releases/tag/gravewright-3d-dice-v0.1.4) e ative-o em **Extensões** dentro de cada mesa. Ele anima até 10 dados por rolagem, ou 15 com explosões, e mantém todos os resultados no chat. Inclui traduções e personalização em uma modal nativa. A aparência dos dados é configurada individualmente.

## Atualizar e remover

Use **Atualizar** nas listas de módulos instalados para instalar uma versão assinada mais recente, mantendo a ativação e as configurações salvas. **Remover** lista as mesas afetadas para confirmação e retira o pacote dessas mesas. Os arquivos e as assinaturas das versões anteriores permanecem inalterados.

Validação local: `python scripts/validate_catalog.py` em um ambiente com `cryptography`.

## Categorias definidas pelo criador

O registro pode incluir `"type": "module"`, `"system"` ou `"django"` e `"tags": ["Tradução", "Idiomas", "Interface"]`. A modal do VTT gera suas categorias a partir dessas tags, separadamente para sistemas e módulos. São aceitas até 24 tags únicas, não vazias, de até 64 caracteres, incluindo acentos. Pacotes Django precisam de ativação explícita pelo proprietário do host, pela administração do VTT, seguida de reinicialização gerenciada; instalar o ZIP não importa seu código Python automaticamente.

As tags fazem parte da assinatura. Alterá-las exige assinar novamente o registro; o ZIP e seu SHA-256 podem permanecer iguais se o pacote não mudou. Este formato exige o suporte a tags do host atualizado.
