# LegendaryOS-Builder

Narzędzie CLI (H#) do budowania obrazów **LegendaryOS**:

* **desktopy / serwery** — ISO, QCOW2, RAW, VMDK, VHD, AMI, GCE przez `bootc-image-builder`,
* **telefony** — GSI (`legendaryos-arm64.img` + `vbmeta.img`) z obrazu kontenera `for-phones`.

Ładny interfejs to biblioteka [`colors`](https://github.com/bit-io/colors) (gradienty, motywy komunikatów,
automatyczne zubażanie kolorów, `NO_COLOR`), a postęp to [`progress-bar`](https://github.com/bit-io/progress-bar)
(spinner z licznikiem czasu przy każdym kroku + pasek całego procesu). Obie zależności w `Bit.hk` są ustawione na `newest`.

## Budowanie narzędzia

```
bit install      # pobiera colors i progress-bar (newest)
bit build        # -> cache/build/release/LegendaryOS-Builder
bit upgrade      # odświeża zależności do najnowszych wersji
```

## Użycie

```
builder list
builder doctor                                           # sprawdza narzędzia, root i miejsce na dysku
builder iso for-desktops <classic|blue|cosmic> [--type iso|qcow2|raw|vmdk|vhd|ami|gce|anaconda-iso]
builder iso for-servers [--type ...]                     # serwer ma jeden obraz (tag :latest), bez gałęzi
builder gsi <classic|blue> [--size 6]            # telefony: tylko classic i blue (bez cosmic)
builder iso for-future                           # planowana edycja (placeholder) — na razie zawsze błąd, kod 2
builder flash [--yes]                                    # fastboot; bez --yes tylko podgląd poleceń
builder checksum | verify                                # SHA256SUMS
builder clean [--all --yes]
```

| opcja | znaczenie |
|---|---|
| `-o, --out DIR` | katalog wyjściowy (domyślnie `out`) |
| `--registry URL` | rejestr obrazów (domyślnie `ghcr.io/legendaryos-linux-system`) |
| `--type T` | typ obrazu dla `iso` |
| `--arch amd64\|arm64` | architektura (iso: amd64, gsi: arm64) |
| `--size GB` | rozmiar `system.img` dla GSI (6) |
| `-v, --verbose` | pełny output kroków zamiast spinnera |
| `-n, --dry-run` | tylko wypisz polecenia |
| `--keep` | zachowaj `rootfs` i `system.raw.img` |
| `--no-checksum` | pomiń `SHA256SUMS` |
| `-y, --yes` | potwierdź operacje destrukcyjne / flash |
| `--no-color` | bez kolorów (też `NO_COLOR=1`, `CI`, `LOS_PLAIN=1`) |

Opcje działają w formie `--out dir` i `--out=dir`. Kody wyjścia: `0` ok, `1` błąd budowania, `2` błędne argumenty.

## Instalator Anaconda (ISO)

Dla `--type iso` i `--type anaconda-iso` Builder zapisuje `<out>/installer.toml` i montuje go jako `/config.toml` do
`bootc-image-builder`. Domyślnie ten instalator jest bezobsługowy (instaluje na pierwszy dysk, bez konta). Plik robi z niego
interaktywny: własny kickstart bez partycjonowania i użytkownika oraz moduły Anacondy **Users**, **Localization** i **Timezone**
(ekrany: dysk, język, klawiatura, strefa czasowa, użytkownik i hasło). To samo robią workflowy w repozytorium LegendaryOS
(`installer/anaconda.toml`).

**Autologowanie:** Anaconda nie ma pola „autologowanie”. Zamiast tego służy pole „Wymagaj hasła do tego konta”:
z hasłem — ekran logowania pyta o hasło, bez hasła (pole odznaczone) — system loguje to konto automatycznie
(`legendaryos-autologin.service` w obrazie).

## Gałęzie

| gałąź | środowisko | for-desktops | for-phones |
|---|---|---|---|
| `classic` | KDE Plasma + PxDE | tak | tak |
| `blue` | Blue Environment (HackerOS) | tak | tak |
| `cosmic` | COSMIC (System76) | tak | — |

Dawna nazwa `blue-environment` działa nadal jako alias gałęzi `blue`. `for-servers` nie ma gałęzi (jeden obraz, `:latest`).

## Edycja for-future (planowana)

`for-future` jest widoczna w `builder list` i `builder help`, ale to placeholder: `builder iso for-future` i `builder gsi for-future`
kończą się komunikatem i kodem wyjścia `2`, także z `--dry-run`. Po uruchomieniu edycji usuń ją z `is_planned` w `src/images.h#`.

## Co nowego w 0.4.0

* Nowa edycja `for-future` jako placeholder (planowana, jeszcze nie do zbudowania).

## Co nowego w 0.3.0

* Gałęzie: `classic`, `blue` (dawniej `blue-environment`, alias zostaje) i `cosmic` (tylko desktopy). Telefony mają tylko `classic` i `blue` —
  `builder gsi cosmic` kończy się czytelnym błędem.

## Co nowego względem 0.1.0

* Poprawka: `env::args()` zwraca też `argv[0]` — dawniej polecenia były czytane z przesunięciem.
* Spinner z czasem i pasek postępu na każdym kroku, logi kroków w `<out>/logs/NN-krok.log`, końcówka logu przy błędzie.
* `for-servers` ma jeden obraz (`:latest`) — `builder iso for-servers`; podanie gałęzi jest ignorowane z ostrzeżeniem.
* ISO: dołączana konfiguracja instalatora Anaconda (tworzenie użytkownika, język, strefa czasowa).
* Wiele typów obrazów (`--type`), architektura, rozmiar GSI, `--dry-run`, `--verbose`.
* `doctor`, `flash`, `checksum`, `verify`, `clean`, automatyczne `SHA256SUMS`, lista wyników z rozmiarami.
* Czytelny podział na moduły: `ui`, `exec`, `opts`, `iso`, `gsi`, `doctor`, `artifacts`, `images`, `sh`.

## Wymagania

`podman`; (iso) `bootc-image-builder` (obraz kontenera); (gsi) `e2fsprogs`, `android-tools` (`img2simg`, `avbtool`, `fastboot`),
root dla `mkfs.ext4 -d` i `podman --privileged`.

## Licencja

GPL-3.0 (zgodnie z plikiem `LICENSE`)
