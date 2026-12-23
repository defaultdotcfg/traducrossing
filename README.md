# TraduCrossing

> Animal Crossing (GameCube) em **Português do Brasil**.
> *Anteriormente chamado de ACBR.*

O **TraduCrossing** traduz o Animal Crossing do GameCube para o português brasileiro. O projeto tem duas frentes, cada uma com seus próprios patches e versões:

| Versão | O que é | Para quem |
|---|---|---|
| **AC Vanilla** | O jogo original, em português. Inclui um patcher de tradução para o **[Nookery](https://github.com/flyngmt/Nookery)** (o port nativo do jogo para Windows). | Quem joga no Dolphin, no Wii, no GameCube ou no Nookery. |
| **AC Deluxe** | A tradução do *[Animal Crossing Deluxe](https://cuyler36.github.io/acdx/)*, projeto do Cuyler. | Quem joga o Deluxe já com o patch original dele aplicado. |

> [!NOTE]
> Este é um projeto de uma pessoa só. Uso ferramentas de IA para agilizar a tradução e depois aplico correções textuais e de diálogos fora de contexto. Ainda pode haver erros de concordância ou frases mal encaixadas. Se encontrar algum, abra uma *issue*.

**Plataformas testadas:** emulador Dolphin, Nintendo Wii e GameCube.
**Ports:** até o momento, a tradução só foi feita para o Nookery.

---

## Índice

- [AC Vanilla](#ac-vanilla)
  - [O que você precisa](#o-que-você-precisa)
  - [Aplicando o patch](#aplicando-o-patch)
  - [Jogando pelo Nookery](#jogando-pelo-nookery)
- [AC Deluxe](#ac-deluxe)
- [Problemas comuns](#problemas-comuns)
- [Agradecimentos](#agradecimentos)

---

## AC Vanilla

### O que você precisa

Para o patch `.xdelta` funcionar, a sua cópia do jogo precisa ser **exatamente** esta:

| Propriedade | Valor |
|---|---|
| Jogo | Animal Crossing (USA), **GAFE01**, Rev 0 |
| Tamanho | 1.459.978.240 bytes |
| MD5 | `7853049CCD0C1E2BFFEB5B12393A5409` |
| SHA-1 | `2D2B1FA3883F49AF779CE9CA133DB3BE17BE8F32` |
| SHA-256 | `CA870A9C11AE26CD4D3FB94BEFD7ECBD075C36244589061D22E3DDC4552DC379` |

Precisa ser a ISO "crua" de 1,4 GB. Arquivos `.rvz`, `.gcz`, `.ciso` ou ISOs já reduzidas/modificadas não funcionam. Se o hash não bater, a ISO de origem é outra.

### Aplicando o patch

1. Baixe o `.xdelta` da versão desejada na aba **Releases**.
2. Acesse o aplicador online: <https://kotcrab.github.io/xdelta-wasm/>
3. Em **Source file**, escolha a ISO do jogo. Em **Patch file**, escolha o `.xdelta` da tradução.
4. Clique em **Apply patch** e aguarde o download da ISO traduzida.

Se preferir um programa local, serve qualquer aplicador de xdelta3, como o Delta Patcher ou o próprio `xdelta3`:

```
xdelta3 -d -s "Animal Crossing (USA).iso" ACBR_1.1.xdelta ACBR_1.1.iso
```

A ISO gerada é "enxuta" (cerca de 27 MB), sem o preenchimento do disco. Abra-a normalmente no Dolphin ou use-a no Wii (Nintendont) ou no GameCube (Swiss).

### Jogando pelo Nookery

1. Aplique o patch `.xdelta` como acima e selecione a ISO traduzida no Nookery.
2. Dentro da pasta `nookery` do pacote, abra o **`Aplicar-Patch.bat`**.
3. Arraste o `Nookery.exe` para a janela e aguarde.

O patcher traduz os textos fixos do próprio executável (como "I'm new", que vira "Novato") e, se você usa um pack de texturas, copia as imagens de menu traduzidas (dias da semana, meses, inventário, mapa e outras) para `texture_pack\GAF`. Ele cria um backup (`Nookery.exe.bak`) e pode ser desfeito rodando o script com `-Restaurar`.

Se as imagens novas não aparecerem, apague `texture_pack\texture_cache.bin`. O Nookery refaz o cache.

---

## AC Deluxe

> [!WARNING]
> O patch do Deluxe **não funciona** com a ISO original do Animal Crossing. A sua cópia precisa já ter o **patch original do Deluxe aplicado**.

A ISO de origem deve ter:

| Propriedade | Valor |
|---|---|
| MD5 | `5fddad58d8bc11f126b853fd62eb7fbf` |
| SHA-1 | `c3ca7f7f773665d55d54afd5fdee1bf0d390562e` |
| SHA-256 | `815f330a7b19f1f8e9d4b67a3754f8390d501fb96d81a6b560a5ef37a4aee42c` |

Para aplicar:

1. Acesse <https://kotcrab.github.io/xdelta-wasm/>.
2. Em **Source file**, escolha a ISO do Deluxe (já com o patch original). Em **Patch file**, escolha o `.xdelta` da tradução.
3. Clique em **Apply patch** e aguarde o download da ISO traduzida.

---

## Problemas comuns

**O aplicador diz que o patch não confere / a ISO gerada não abre.**
A ISO de origem não é a esperada. Confira o tamanho e os hashes das tabelas acima.

**Como conferir os hashes no Windows?**
No PowerShell: `Get-FileHash "caminho\da\iso" -Algorithm SHA256` (use `MD5` ou `SHA1` para os outros).

**Um texto ficou cortado ou fora do balão.**
Pode acontecer em algumas falas. Abra uma *issue* com um print e o número da mensagem, se souber.

---

## Agradecimentos

- **tpwrules**, pelo [ARCTool](https://github.com/tpwrules/ARCTool)
- **[Nookery](https://github.com/flyngmt/Nookery)**
- **[Cuyler](https://github.com/cuyler36)**, criador do [Animal Crossing Deluxe](https://cuyler36.github.io/acdx/)

*Animal Crossing é marca da Nintendo. Este é um projeto de fãs, sem fins lucrativos, e não inclui nenhum arquivo do jogo.*
